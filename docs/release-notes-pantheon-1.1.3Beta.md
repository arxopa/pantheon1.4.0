# Pantheon 1.1.3 Beta Release Notes

Pantheon 1.1.3 Beta is a preserved validation snapshot after repository restoration, DeepSeek dialogue audit, and final beta packaging of the currently verified codebase.

## Highlights

- the restored repository state was kept intact and documented without overstating incomplete specialist-agent phases;
- specialist agents remain correctly packaged as `Phase 1` only: shared base contract, registry, protected API, and `!agent` command surface;
- explicit social load profiles now run reproducibly on default settings because `server/testing/load-test.mjs` uses safe mode-specific concurrency for `social-rooms` and `social-governance`;
- DeepSeek-facing reports were synchronized so the snapshot clearly separates implemented scope from pending `Phase 2` and `Phase 3` specialist-agent work.

## Validation

Validated for 1.1.3 Beta with:

- `npm run check`
- `npm run beta:test`
- `npm run beta:admin`
- `npm run beta:scenarios`
- `npm run coverage:runtime`
- `BETA_LOAD_MODE=social-rooms npm run beta:load`
- `BETA_LOAD_MODE=social-governance npm run beta:load`

Measured explicit social load results in this packaging run:

- `social-rooms`: `12` requests, `p95 68ms`, `max 68ms`, healthy runtime;
- `social-governance`: `8` requests, `p95 52ms`, `max 52ms`, healthy runtime with expected coalition conflict status `409`.

## Release Notes

- this beta snapshot does not claim async specialist jobs, FEM child workers, planner-backed routing, `ethics-validator`, `scheduler-optimizer`, or `agent-burst`; those remain future implementation work;
- the purpose of this package is to preserve a truthful, runnable checkpoint before the next specialist-agent expansion;
- future Copilot passes must re-audit the code surface before upgrading these pending items to completed report status, and must keep `lastchanges.md`, `fullreportfordeepseek.md`, and the `report:deepseek` rollover flow synchronized;
- `README.md` and `docs/pantheon.md` are now synchronized with the same `1.1.3-beta` release boundary so the public overview, dossier, and DeepSeek-facing reports no longer describe different package states;
- the saved snapshot is intended for transfer as `pantheon1.1.3Beta`.
