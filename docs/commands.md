# Commands

[← Back to the front page](../README.md)

Type these in chat. In the replay screen, the **Console** button takes `#aar` commands without the
`#aar` (for example `seek 0:30`).

## Recording on the server: `#aarrec`

Game Masters and admins (also through RCON).

| Command | Does |
|---|---|
| `#aarrec start` | Start recording |
| `#aarrec start Op Thunder` | Start recording with an operation name in the file name (`2026-12-21_01-23-12_Op-Thunder.aar`) |
| `#aarrec name Op Thunder` | Name the recording being made (this file now, and any later parts) |
| `#aarrec rename <number> <name>` | Rename a saved recording on the server (number as in `#aar get`); its date and time stay at the front |
| `#aarrec stop` | Save and stop |
| `#aarrec status` | Recording or not, and for how long |
| `#aarrec settings` | Show the recording settings |
| `#aarrec set <setting> <value>` | Change one (see [Settings](settings.md)), e.g. `#aarrec set split 30` |
| `#aarrec cleanup` | Delete recordings older than "Delete recordings after" now (server admins only) |

## Getting recordings: `#aar`

Game Masters and admins.

| Command | Does |
|---|---|
| `#aar get` | List the server's recordings |
| `#aar watch latest` / `watch <number>` / `watch <name>` | Watch one without saving (PC and console) |
| `#aar get latest` / `get <number>` / `get <name>` | Save one to your PC |
| `#aar get status` | How the download is going |
| `#aar get stop` | Stop the running download (nothing is kept) |

## Your own recordings

| Command | Does |
|---|---|
| `#aar` / `#aar menu` | Open or close the replay screen |
| `#aar list` | Recordings in your RRC_AAR folder |
| `#aar load <number>` | Load one |
| `#aar delete <number>` | Delete one from your PC |
| `#aar rename <number> <name>` | Rename one on your PC |
| `#aar unload` | Remove the replay |
| `#aar status` | Where you are in the replay |

## Playing

| Command | Does |
|---|---|
| `#aar play` / `pause` | Play / pause |
| `#aar speed 4` | Playback speed (0.1 to 16) |
| `#aar seek 12:30` | Jump to a time |
| `#aar skip -30` | Jump back / forward in seconds |

## Cameras and units

| Command | Does |
|---|---|
| `#aar who` / `who all` | List the units (players, or everyone) |
| `#aar follow <number>` | 3rd person on a unit |
| `#aar pov <number or name>` | First person on a unit |
| `#aar free` | Free camera |
| `#aar povstyle normal / invis / helmet / gun` | Which first-person view |
| `#aar freeze on` / `off` | Paused: soldiers hold perfectly still (setting "Freeze soldiers when paused") |
| `#aar quiet on` / `off` | No breathing or voices from soldiers while paused, nor from the dead |
| `#aar camlock` | 3rd person: keep the camera angle as the unit turns (again to switch off) |
| `#aar find <name>` | Show only units whose name contains that (`#aar find` clears it) |

## Quick switches

| Command | Does |
|---|---|
| `#aar tracers on / off` | Tracers |
| `#aar wounds on / off` | Injury tags and blood |
| `#aar sound on / off` | Sounds |
| `#aar anim on / off` | Walking animations |

## Troubleshooting

| Command | Does |
|---|---|
| `#aar debug on` / `off` | Debug mode: every detail in the log plus a debug file (stays on until switched off) |
| `#aar coverage` | Checks every prefab of the game and loaded mods and writes how well the replay can show each to `profile/RRC_AAR/coverage.csv` (run it with the server's mods loaded) |
| `#aar padtest` | Controller check: logs the controller buttons the replay sees (again to stop) |
| `#aar tune sleep 1500` | Units further than this (m) from the camera rest, to save performance |
