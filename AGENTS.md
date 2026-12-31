# AGENTS.md

Conventions for coding agents in this Vintage Story Wayfinding mod repo. Describe and change only what is on `main`.

## Stack and layout

- C# / .NET 10 (`net10.0`). `global.json` pins SDK `10.0.100` with `rollForward: latestFeature`.
- Game target: Vintage Story 1.22 (`ci/vs-version.txt` is `1.22.7`). Mod id `wayfinding`, version in `Wayfinding/modinfo.json`.
- Solution: `Wayfinding.sln`.
  - `Wayfinding/` — mod (`WayfindingModSystem`, map, HUD, commands, teams). References game assemblies.
  - `Wayfinding.Pathing/` — game-free planner. Public members need XML docs (`CS1591` is an error).
  - `Wayfinding.Pathing.Testing/` — test doubles (`FakeGrid`, `ReferenceSearch`). Never shipped.
  - `Wayfinding.Pathing.Tests/` and `Wayfinding.Tests/` — xUnit. `Wayfinding.Tests` links `Wayfinding/Infra/*.cs`.
- There is no `Directory.Build.*`. Game-reference guards are copied per project; keep those copies identical.
- Shared build, CI, and bootstrap changes (`*.csproj` layout, `global.json`, `Directory.Build.*`, `.sln`, workflows, `scripts/bootstrap-box.sh`) need the Eng Lead's OK.

## Build and test

Fresh box: `./scripts/bootstrap-box.sh` installs the SDK from `global.json` into `~/.dotnet`. It does not download the game.

```bash
# Tests. No game install. CI unsets VINTAGE_STORY for this.
unset VINTAGE_STORY
dotnet test

# Mod Release. Needs a local 1.22 install that contains VintagestoryAPI.dll.
export VINTAGE_STORY=/path/to/vintagestory
dotnet build -c Release
```

- This repo has no reference-stub projects. `dotnet test` from the root succeeds with `VINTAGE_STORY` unset. `dotnet build -c Release` fails until `VINTAGE_STORY` points at a real install (or CI's acquired server).
- Never copy, commit, or vendor game DLLs. The mod project HintPaths them from `$(VINTAGE_STORY)` with `Private=false`. Pathing, Testing, and both test projects fail the build if they reference a game assembly.
- Release writes `Releases/wayfinding_<version>.zip` (`modinfo.json`, `Wayfinding.dll`, `Wayfinding.Pathing.dll` only).
- Default tests skip wall-clock perf. Opt in with `WAYFINDING_PERF=1 dotnet test -c Release --filter Category=Perf`.
- Before review, mutate the code under test and confirm the new or changed test goes red.

CI (`.github/workflows/ci.yml`), required on PRs and `main`:

- `guard-and-unit-tests` — `dotnet test` with `VINTAGE_STORY` unset.
- `build-and-load` — Release against the 1.22.7 dedicated server, assert the zip, headless load (`[wayfinding] loaded on Server`). The zip is not uploaded.
- `build-and-load (unstable)` is `continue-on-error` and does not block.

No licensed game client runs in agents. In-game checks go to Linear FDY-60 (Jakob's Phase 1 QA pass).

## Threading and sides

- `Wayfinding.Pathing` has no game API and no rendering. `FineAStar` reads an `IBlockGrid` only.
- World, chunk, and block access stays on the game main thread. `BlockGridSnapshotBuilder` is main-thread, time-sliced in design; `Build()` yields an immutable `BlockGridSnapshot` for the planner. The game-side snapshot adapter is not on `main`.
- `NavTargets` is main-thread only (`Current` / `Changed`).
- `modinfo.json` side is `Universal`. On `main`, `StartClientSide` owns map, HUD, input, `.nav`, and teams. `StartServerSide` only runs the version gate. Every PR still has to say which side the new code runs on. Server-authoritative routing is Phase 2b and gated.
- Teammate visibility is fail-closed: `ITeammateVisibility.IsVisibleTeammate`. Unknown or non-sharing players stay hidden.

## UI and rendering

- Overlay: `WayfindingMapLayer` (`MapLayer`). `EnumDialogType.HUD` is the minimap; `EnumDialogType.Dialog` is the world map. Only the world map may select a target.
- Selection is `MapLayer.OnMouseUpClient`. Press point comes from `capi.Event.MouseDown`. Same button, Euclidean distance ≤ 5 px (`MapClick.DragThresholdPixels`). Bindings: `CtrlLeft` (default), `Middle`, or `Both`. A click on a player applies the privacy filter first.
- Hotkeys: `capi.Input.RegisterHotKey` / `SetHotKeyHandler`, `HotkeyType.HelpAndOverlays`. Ctrl+Shift+N toggle route, Ctrl+Shift+X clear, Ctrl+Shift+C cycle pinned waypoints.
- UI talks to navigation only through `NavTargets` (`Current`, `Changed`, `SetWaypoint`, `SetCoordinate`, `Off`) and `ITeammateVisibility`.
- `WayfindingModSystem.Dispose` releases renderers and handlers, then nulls `capi` last. `WayfindingMapLayer.Dispose` releases meshes and textures and unhooks `MouseDown`.

## Pathing (on `main`)

- Production search: `FineAStar`. Oracle: `ReferenceSearch` in `Wayfinding.Pathing.Testing` (Dijkstra, never shipped). Search changes need parity tests vs `ReferenceSearch` on seeded grids (path cost and reachability).
- `HierarchicalPlanner` sits on `CoarsePlanner` and `FineAStar`. `BuildPlanner` sits on `FineAStar`. Build moves default off (`BuildMoveOptions.Enabled`).
- `ClimbCostModel.Evaluate` is the block-level cost function. Keep the heuristic admissible (`FineAStarTests.Heuristic_NeverOverestimates_TheOracleCost`). Unknown cells yield `MoveVerdict.Unknown`, never `Ok`. Default `DownhillPenalty` is 1.
- On `main` the coarse grid is `HeightGrid` / `HeightGridSnapshot`. `HeightChunk`, `HeightCache`, `LayeredHeightGrid`, and `HeightCacheFile` are not on `main`.
- Tests: deterministic xUnit, fixed seeds. Default suite asserts work counts, not wall clock.

## PRs and merge

- Every change goes through a PR. Do not push `main`, force-push, or rewrite history. Merge `main` into a PR branch only to resolve a real conflict.
- Use `.github/pull_request_template.md`. Ticket keys are Linear `FDY-##`. Jira `KAN` is read-only; FDY numbers differ from KAN numbers.
- Status lives in Linear workspace `10min2y`, team Engineering (`FDY`). Design spec lives outside this repo (Phase 1 acceptance in design §8.1).
- Required checks: `guard-and-unit-tests` and `build-and-load`. Done means those checks are green on `main` after merge.
- Reviews: one pass per head sha. Report bugs, security, data loss, contract/threading, and untested risky logic. Each finding says what the code does, what goes wrong, and how to fix it. Nits go to a follow-up ticket. Re-review after any rebase. Process detail: Linear FDY-41.
- Merge is squash only, match-head-commit. Squash body: `Part of FDY-xxx` and `Approved-by: <reviewer> at <sha>`. No closing keywords; tickets close in Linear.
- When parallel tickets touch the same files, land a tiny shared-skeleton PR first.
- Agents ship code and PRs. Jakob runs deploys, Mod DB uploads, and the in-game QA session.
- Work through the forge API and cloud agents.

## Gated work

- Wayfinding is paused after Phase 1 until Jakob OKs a restart. Do not start paused Phase 2a work.
- Phase 2b (`gated` / `phase-2b` tickets, including FDY-37–FDY-40) does not start without Jakob's approval (gate FDY-36).

## Never

- Commit or print game files, game DLLs, server archives, zips, API dumps, secrets, AWS account ids, or emails (also keep those out of tickets, PRs, and commits).
- Reference game assemblies from `Wayfinding.Pathing` or the test projects.
- Treat Unknown terrain as walkable or as `MoveVerdict.Ok`.
- Show a player who fails `ITeammateVisibility`.
- Start gated Phase 2b work, or resume paused Wayfinding work, without Jakob's OK.
- Change shared build, CI, or bootstrap setup without the Eng Lead's OK.
- Merge without the assigned reviewer's approval at the current head sha and green required checks.
