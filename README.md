# Invokyr More Players

Raises the player limit for games you host from 6 to `MaxPlayers` (12 by default, up to 16).

## What it changes
- The network and Steam lobby limits, so more players can join.
- Players past the sixth get a player slot, a character and a spawn point. The game has 13 characters and 6 spawn points, so characters only repeat from the fourteenth player on, and spawn points are shared.

## Experimental
This is a first version. The game is built around 6 players, and some of it may not make room for more. The portraits and chairs at the game table, and the list of dead players while spectating, are the likeliest places. Please report what breaks, and with how many players.

## Notes
- The host needs the mod. Players joining by invite or room code don't. To see a full lobby (6 or more players) in the lobby browser, the joining player needs it too.
- Set `MaxPlayers` in `BepInEx/config/com.darkharasho.invokyr.moreplayers.cfg` before you create the game.
- Needs BepInEx 6 for IL2CPP (be.755 or newer).

## Building
- `scripts/package.sh` builds the DLL and the package zip in `dist/` (against `~/.cache/invokyr`, or `lib/refs` in CI; `scripts/update-refs.sh` refreshes both from the game).
- Install a build with HML: `hml install nexus-invokyr dist/darkharasho-InvokyrMorePlayers-<version>.zip --profile Dev`.
- Release: bump the version in `Plugin.cs`, the csproj, `thunderstore/manifest.json` and `CHANGELOG.md`, then push tag `v<version>`.
