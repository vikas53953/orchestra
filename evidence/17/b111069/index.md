<!-- orchestra-evidence -->
## Evidence for `b111069`

Head `b111069` vs base `78ba1ae` · [CI run](https://github.com/vikas53953/orchestra/actions/runs/48616030728) · PR #17 · [all files](https://github.com/vikas53953/orchestra/tree/evidence/evidence/17/b111069)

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
| unit tests duration | 29370 ms → 28237 ms (−1133 ms, −3.9%) |
| cold start to first screen, Home or Setup (median of 3) | 671 ms → 396 ms (−275 ms, −41.0%) |

### Before / after (1440×900, reduced motion)

No screen files changed in this PR (renderer, copy.ts, tokens.css), so no pictures.