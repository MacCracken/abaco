# 003 — Unit registry: two maps + lookup order

`UnitRegistry` (`src/units.cyr`) keeps **two** cstr-keyed hashmaps, not one:

- `reg_sym` (offset `+8`) — **exact-case** map. Holds each unit's canonical
  symbol (`"m"`, `"km"`, `"Hz"`, `"MW"`, `"mW"`) plus a fixed list of
  lowercase spellings of SI symbols registered with `reg_spelling` (`"hz"`,
  `"ml"`, `"kw"`, `"c"`). These match only exactly as written.
- `reg_low` (offset `+16`) — **case-insensitive** map. Holds full names and
  aliases, lowercased (`"meter"`, `"kilometre"`, `"kph"`), including the
  non-SI abbreviations whose case means nothing (`"mi"`, `"lb"`, `"gal"`,
  `"mph"`). Symbols are **not** folded into it.

`UnitRegistry_find(r, query)` resolves in a fixed order — **order matters**:

1. `NULL` → not found.
2. Exact hit in `reg_sym`.
3. Else a query more than one byte longer than the longest `reg_low` key is not
   found; any other is lowercased in a 128-byte buffer on the stack and looked
   up in `reg_low`. Only a query past 127 bytes, possible when the caller has
   registered a name about that long, takes memory from the heap (2.9.1; before,
   every such lookup kept a copy or two).
4. Else, if the lowercased query ends in `s` (ASCII 115) and at least three
   bytes remain without it, strip the `s` and retry `reg_low` — the plural
   fallback (`"meters"` → `"meter"`, `"tonnes"` → `"tonne"`).

A `reg_low` key that two different units claim is stored as **0** (ambiguous)
and refused, rather than answering with whichever unit registered last.
`test_units::test_lookup_policy` asserts that no built-in key is ambiguous, so
a clashing new alias fails the suite.

Both maps are the stdlib cstr-keyed open-addressing hashmap (content hash, not
pointer identity), so a user-supplied query string matches a stored literal by
bytes. Lookups are O(1) amortized.

## Why symbols are not case-folded (2.4.9)

Through 2.4.8 `_reg_index` also stored every symbol lowercased in `reg_low`.
SI prefix symbols differ only by case (m milli / M mega, p pico / P peta), and
b (bit) differs from B (byte), so folding:

- **overwrote keys**: `"mw"` held milliwatt (registered after megawatt) and
  `"kn"` kilonewton, so `MW` in any other case was 10⁹ too small and `kN`
  became a knot. `nl_parse` lowercased its whole input, so every natural-
  language query took that path.
- **resolved units abaco does not have** onto ones it does: `mHz` → MHz,
  `Mm` → mm, `Mb` → MB, `b` → B, `Cal` → cal, all with `UERR_NONE`.

And the plural strip, which ran on folded symbols too, turned `"ms"` into
metre, `"ns"` into newton and `"Ws"` into watt.

The policy now follows the standards (BIPM SI Brochure Table 7; IEEE 1541 /
IEC 80000-13): a symbol matches only as written; names and aliases match in
any case; non-SI abbreviations are aliases; and a lowercase spelling of an SI
symbol is accepted only from an explicit list, and only exactly as written,
when no other case variant of it is a different unit. Left out on purpose:
`b`, `kb`, `mb`, `gb`, … (bits), `mhz` (mHz), `mj` (mJ), `mw` (MW or mW), `p`
(pico), `t` (tesla).

## Consequences

- A new unit's symbol goes to `reg_sym` and its name to `reg_low` — `reg_add`
  does both; don't `map_set` a map directly. It returns −1, with nothing
  registered, for a null name or symbol, a factor that is 0 or not finite (for
  `reg_add_inv`, not > 0), an offset that is not finite, or refused memory
  (2.9.1). A symbol already in use
  goes to the new unit, and the old one keeps its name. A new alias goes through
  `reg_alias` (any case) or, for a lowercase SI spelling, `reg_spelling`
  (exact case). Never add an alias whose case variants include another unit.
- The plural strip is byte-naive (`"gauss"` would try `"gaus"`); it only
  applies to names and aliases, so a strip that lands on nothing is a benign
  miss.
- Regression coverage: `test_units.tcyr::test_lookup_policy`,
  `test_registry_integrity`, `test_hashmap_collisions` (LOW-9b), and
  `fuzz_units` (`"<letter>s"` never resolves).

## One rounding (2.9.1)

A conversion between two linear units is `(x + o₁)·F₁/F₂ − o₂`, and most factors are
no f64 (0.3048, 5/9, π/180). Each built-in unit is registered by its exact ratio
(`_reg_add_ratio`, `_reg_add_pi`), and `_unit_low` holds what rounding the factor
left out, so the pair carries about 106 bits. `_reg_linear` forms the quotient
first, in double-double, and rounds once at the end:

- the result is the f64 nearest to the exact one, or, where it is subnormal, at
  most one unit off. A temperature above about 1e30 that would be a tie but for
  its offset rounds to even, one unit off: nothing kept is that small;
- `x·F₁` cannot overflow or underflow on the way (1e308 km is 6.2e307 mi);
- a unit registered through `reg_add` has a plain f64 factor and a low part of 0:
  its conversions are as good as that factor;
- an offset is its f64, with no low part, so the kelvin's is the f64 nearest to
  273.15. That keeps 273.15 K at 0 °C and 32 °F, and not at −2.3e-14 °C, and it
  leaves every conversion from or to K off by the 2.3e-14 that this f64 is low (4.1e-14
  in °F) before the rounding: 762 K is 911.9300000000001 °F and 300 K is
  26.850000000000023 °C. That is one unit at most for a result of 256 or more, and many
  units for one near 0.
