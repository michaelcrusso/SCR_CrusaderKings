# TrigScript (Remastered) — Crusader Kings

Britain vertical slice entry for scmJS. Remastered-only (`program()`).

## Layout

| File | Role |
|------|------|
| `main.ts` | Frame loop, nation select, sieges, economy (P1/P2) |
| `initialization.ts` | Staged board refresh (batched) + doodad enable |
| `eud-patches.ts` | DatEdit / Firegraft `applyEudPatches` (`game` + `setMemory`; re-export from EE2) |
| `constants.ts` | Province tables / command ids |
| `military.ts` / `diplomacy.ts` / `events.ts` | Empty Phase 3 stubs |
| `main.test.ts` | Simulator smoke tests |

## Build / simulate (no Remastered window)

```bash
./scripts/scmjs-map test          # preferred
./scripts/scmjs-map test-deploy   # test, then copy into StarCraft Maps/build/
./scripts/scmjs-map --cli         # numbered menu
```

`test` runs the TrigScript **simulator** (not the Remastered GUI). Quirks: [`docs/trigscript-simulator.md`](../docs/trigscript-simulator.md).

Headless engine trace (uses StarCraft *files* + fetched engine, not the Remastered window):

```bash
scmjs map trace "Crusader Kings.scx" --frames 48 \
  --starcraft "$HOME/Games/battlenet/drive_c/Program Files (x86)/StarCraft"
```

## TrigScript constraints (important)

Most actions need **build-time** players, locations, and memory addresses. Variable `owner` in `createUnit` / variable addresses in `setMemory` / `memory()` are refused. Practical pattern: unroll P1–P8 branches, or `{ owner: AllPlayers }` + `CurrentPlayer`.

Still deferred vs full epScript parity:

- Build-queue fake-train polling (needs per-building EUD addresses)
- Variable-owner levy spawn (needs CurrentPlayer programs or unrolled creates)
- Supply-HUD `setMemory` mirrors (variable amounts not accepted on `setMemory`)

## Cutover

`CK2.edd` no longer loads `.eps` strategic modules. Keep `.eps` until Remastered playtest parity, then delete.
