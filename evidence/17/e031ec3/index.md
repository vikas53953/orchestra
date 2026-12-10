<!-- orchestra-evidence -->
## Evidence for `e031ec3`

Head `e031ec3` vs base `78ba1ae` · [CI run](https://github.com/vikas53953/orchestra/actions/runs/48615517707) · PR #17 · [all files](https://github.com/vikas53953/orchestra/tree/evidence/evidence/17/e031ec3)

CONFIRMED = proven in this CI run · REPORTED = claimed with a link, not re-run here · UNVERIFIED = not proven yet

| check | result | label | note |
|---|---|---|---|
| typecheck | pass | CONFIRMED |  |
| tokens | pass | CONFIRMED |  |
| unit | pass | CONFIRMED |  |
| red-proof | not run | UNVERIFIED | not applicable: this PR does not change both unit tests and app source |
| mutation | cancelled | UNVERIFIED |  |
| build | skipped | UNVERIFIED |  |
| e2e | skipped | UNVERIFIED | recorded replies only \(pre-check\) |
| installer | skipped | UNVERIFIED |  |
| evidence | pass | CONFIRMED |  |
| real-ai | not run | UNVERIFIED | UNVERIFIED until run on owner's PC \(D9\) |

### Numbers (measured on the runner, base → head)

| metric | base → head |
|---|---|
| renderer bundle (gzip) | 57 KB → 57 KB (no change) |
| unit tests duration | 27029 ms → 26673 ms (−356 ms, −1.3%) |
| cold start to first screen, Home or Setup (median of 3) | 353 ms → 360 ms (+7 ms, +2.0%) |

### Before / after (1440×900, reduced motion)

No screen files changed in this PR (renderer, copy.ts, tokens.css), so no pictures.