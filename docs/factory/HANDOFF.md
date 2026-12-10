# HANDOFF — read this first on every run                updated 2026-12-10 18:40 UTC

Pipeline step: C (sprint loop). RUN NORMALLY since 2026-12-10 19:21 UTC (D12): no hourly runs, real-AI manual only.
Sprint 0 close-out waits on Vikas.

## State
- `sprint0/integration` 78ba1ae: Sprint 0 done, real-AI J0 3/3 PASS on his PC (CONFIRMED, 2026-11-23).
- Draft PR #9 sprint0/integration → main: waits on his 15-minute installer check (hard stop: merge to main).
- 24/7 mode switched on 2026-12-10 (STANDING-ORDERS.md). Real-AI workflow runs on push + nightly again.
- Real-AI runner on his PC: being registered 2026-12-10 (until it is online, real-ai jobs queue).
- Sprint 1 branch: `sprint1/integration`, cut from sprint0/integration after the 24/7 PR merges.

## Next
1. Take the lowest `order:` issue labelled `status:todo` + `sprint:1`.
2. Combined CR for Sprint 1 locked journeys (J1-J4) + golden pictures: draft it, park `needs-vikas`.

## Waiting on Vikas
- 15-minute installer check on PR #9 (Sprint 0 gate).
- T-05: refuse a bare repo with "This is a bare repo. Pick a normal repo folder."? (new on-screen words)
- Sprint 1 locked-tests CR approval (when drafted).
