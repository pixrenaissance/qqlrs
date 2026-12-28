# Faster layout and painting, same pixels

This makes the default renderer about two times faster on one core without changing any output.

**Same output**

- All 348 minted pieces match the hashes in `compatibility/baseline.json` at 800 × 1000, as single renders and with `--chunks 2x2`.
- All existing tests pass, and no golden image or baseline was touched.
- Five new tests compare each shortcut with the original calculation.

**Speed** (processor time per piece, one thread, Apple M4, default release build)

| Width | Pieces | qqlrs 0.2.0 | This version | Faster |
|---|---:|---:|---:|---:|
| 800 px | 48 | 1242 ms | 595 ms | 2.09 × |
| 2400 px | 12 | 2153 ms | 1083 ms | 1.99 × |

Measured on a sample of minted pieces, original and changed version in turn, while other programs were running. The gain differs per piece. Native builds are only tested on Apple Silicon so far, not on Intel, Linux or Windows. A WASM build (Node 22, with the unused `text` feature of `raqote` turned off) also matches all 348 pieces, but gains less speed.

**What changed**

- Flow field: a cell is computed when a flow line first enters it, and stores the step instead of the angle.
- Flow lines: eight lines are advanced in turn, so the CPU does not wait for each step.
- Square roots: same Newton steps as before, four values at a time.
- Collisions: the last collider that was in the way is tried first. The rest are filtered eight at a time in `f32` with room for rounding, then the original test decides.
- Rings: two color channels are blended per multiplication, and segments well inside the canvas skip the clipping code.
- Small things: values that are the same for every round of a ring are computed once.

**One API change:** `art::FlowField` no longer exposes the grid of angles as a public field. If someone reads it, I can add a method for that.

This is a fork of [qql-art/qqlrs](https://github.com/qql-art/qqlrs), based on its `0.2.0` branch, under the same licenses.
