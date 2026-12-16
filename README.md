# ASE-IdleServerOptimizer

Lowers the server's tick rate while no players are online to cut idle CPU use, without pausing dino breeding or growth. Full speed comes back the moment a player connects.

For ARK: Survival Evolved (ArkApi 3.56).

## How it works
Lowers the server's tick rate while no players are connected to reduce idle CPU usage, without pausing dino breeding/growth. Restores full speed the moment a player connects.

**Main settings** (all in `config.json`, explained in `config-commented.jsonc`)
- `IdleTickRate`: Tick rate while the server is empty. The server's own rate is the ceiling.
- `EmptyGracePeriodSeconds`: How long the server must be continuously empty before idling starts (1800 = 30 minutes).
- `SaveBeforeIdle`: Once, just before idling starts: save the world, then run one garbage collection.
- `WakeOnConnectSeconds`: Full speed for this long after a first connection attempt / any RCON command (the server manager's save, status ...). 0 = off.
- `FreezeWildDinosWhenIdle`: While idle, wild creatures are slowed to a near standstill (their own time speed). Tames and corpses are left alone. Restored on any wake.

## Install
Copy the files in [`release`](release) into the server's `ArkApi/Plugins/IdleServerOptimizer/` folder and restart (or `plugins.load IdleServerOptimizer`). [`release/config-commented.jsonc`](release/config-commented.jsonc) explains each setting.

## Source

## Source code

The source code is kept private. This repo holds the release only.
