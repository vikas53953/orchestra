<!-- orchestra-evidence -->
## Evidence for `8d6abd4`

Head `8d6abd4` vs base `c31e4a7` · [CI run](https://github.com/vikas53953/orchestra/actions/runs/48627624048) · PR #33 · [all files](https://github.com/vikas53953/orchestra/tree/evidence/evidence/33/8d6abd4)

CONFIRMED = proven in this CI run · REPORTED = claimed with a link, not re-run here · UNVERIFIED = not proven yet

| check | result | label | note |
|---|---|---|---|
| typecheck | pass | CONFIRMED |  |
| tokens | pass | CONFIRMED |  |
| unit | pass | CONFIRMED |  |
| red-proof | not run | UNVERIFIED | not applicable: this PR does not change both unit tests and app source |
| mutation | pass | CONFIRMED |  |
| build | pass | CONFIRMED |  |
| e2e | pass | CONFIRMED | recorded replies only \(pre-check\) |
| installer | pass | CONFIRMED |  |
| evidence | pass | CONFIRMED |  |
| real-ai | not run | UNVERIFIED | UNVERIFIED until run on owner's PC \(D9\) |

### Numbers (measured on the runner, base → head)

| metric | base → head |
|---|---|
| renderer bundle (gzip) | 57 KB → 57 KB (no change) |
| unit tests duration | 26735 ms → 26646 ms (−89 ms, −0.3%) |
| cold start to first screen, Home or Setup (median of 3) | 370 ms → 372 ms (+2 ms, +0.5%) |

### Before / after (1440×900, reduced motion)

No screen files changed in this PR (renderer, copy.ts, tokens.css), so no pictures.