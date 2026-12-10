# HANDOFF — read this first on every run                updated 2026-12-10 19:25 UTC

Pipeline step: C (sprint loop). RUN NORMALLY since 2026-12-10 19:21 UTC (D12): no hourly runs, real-AI manual only.
Sprint 0 close-out waits on Vikas.

## State
- `sprint0/integration` 78ba1ae: Sprint 0 done, real-AI J0 3/3 PASS on his PC (CONFIRMED, 2026-11-23).
- Draft PR #9 sprint0/integration → main: waits on his 15-minute installer check (hard stop: merge to main).
- 24/7 was on 2026-12-10 18:20-19:21 UTC (D11), then paused (D12). Real-AI workflow is manual only.
- Real-AI runner on his PC: registered as vikas-pc-orchestra (label orchestra-realai); its logon task is disabled. Start it by hand for a manual run.
- Sprint 1 branch: `sprint1/integration`, cut from sprint0/integration when Sprint 1 work starts.

## Next
1. Take the lowest `order:` issue labelled `status:todo` + `sprint:1`.
2. Combined CR for Sprint 1 locked journeys (J1-J4) + golden pictures: draft it, park `needs-vikas`.

## Waiting on Vikas
- 15-minute installer check on PR #9 (Sprint 0 gate).
- T-05: refuse a bare repo with "This is a bare repo. Pick a normal repo folder."? (new on-screen words)
- Sprint 1 locked-tests CR approval (when drafted).
