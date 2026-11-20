# PATTERN_ADOPTION

`chronoshift` declares its relationship to the WyattAu pattern canon
(`github.com/WyattAu/pattern-standards`). Machine-checked by
`pattern-standards/scripts/adoption-check.py`.

| Pattern | Status | Evidence |
|---|---|---|
| P20 | adopted | src/lib.rs:34 (`Clock` trait: time is injected, callers never read the wall clock directly), src/real.rs:11 (`SystemClock` production impl), src/mock.rs:132 (`MockClock` sim impl behind the same trait) |
| P64 | adopted | tests/proptest.rs:4 (generated-input invariants: advance monotonicity, set exactness, elapsed non-negativity) |

## Not claimed

- P8 (dual-frame temporal anchors): the canon pattern is civil-time and
  DST anchoring; the crate stores UTC instants only (src/lib.rs:36) and
  has no zone or recurrence domain. Omitted.
- T38 (vector clocks): no causal-ordering machinery exists. The
  monotonicity requirement (REQUIREMENTS.md:13) is a clock property,
  not a vector clock. Omitted.
