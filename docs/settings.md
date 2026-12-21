# Settings

[← Back to the front page](../README.md)

Change them with the **Settings** button in the replay screen (click a value to change it), or on
the server with `#aarrec set <setting> <value>`. They're kept in `profile/RRC_AAR/settings.txt`.

The recording settings that count are the ones **where the recording is made**. When you're connected
to a server as Game Master or admin, the **Recording** column of the Settings panel shows and changes
**the server's** settings (its heading says "Recording on the server"). The server checks who is
asking and logs every change. In a local session the column changes your own settings. The
**Replay** column is always your own.

## Recording (used from the next recording)

| Setting | `#aarrec set` name | Default | What it records |
|---|---|---|---|
| Soldiers | `people` | On | Everyone on foot and in vehicles |
| Vehicles | `vehicles` | On | Driving, lights, engine, turret aim |
| Shots and tracers | `shots` | On | Every shot, vehicle guns and rocket pods included |
| Grenades and rockets | `explosives` | On | Grenades, launchers, rockets, mines and charges, explosions |
| Who killed whom | `kills` | On | Killer, weapon and distance for every death |
| Injuries | `injuries` | On | Wounds, bleeding, tourniquets |
| Uniforms and gear | `gear` | On | Clothing, weapons, gadgets |
| Destruction | `destruction` | On | Wrecks, collapses, walls, fences, windows |
| Game Master objects | `props` | On | Placed objects and their removal |
| Time of day and weather | `weather` | On | Clock, date, weather and wind |
| Flashlights | `lights` | On | Flashlights on / off |
| Doors and gates | `doors` | On | Doors and gates opening and closing |
| Bipods and resting the gun | `deploy` | On | Bipod out / folded, resting the gun |
| Scope zoom level | `zoom` | On | Zoom of variable scopes |
| Vehicle parts broken | `vparts` | On | Rotor blades, wheels, tyres and tracks breaking |
| Tell players start / stop | `notice` | On | A short on-screen notice for everyone |
| Detail | `detail` | High | High / Normal / Low: how often units are sampled |
| New file every | `split` | One file | 15 / 30 / 45 / 60 minutes |
| Stop recording after | `limit` | No limit | 30 minutes to 3 hours |
| Download speed (server) | `dlspeed` | Normal | Slow / Normal / Fast (18 / 36 / 72 KB/s per download) |
| Delete recordings after | `keepdays` | Never | 7 / 14 / 30 / 60 / 90 days. **Server admins only.** See [Server setup](server-setup.md) |

On / off settings take `on` or `off`, e.g. `#aarrec set weather off`. Times are in minutes:
`#aarrec set split 30`, `#aarrec set limit 0` (no limit).

## Replay (applied at once, on your own PC)

| Setting | Default |
|---|---|
| Menu size | 100 % (70 to 130 %, for 1080p to 4K screens) |
| Sounds | On |
| Tracers | On |
| Injury tags and blood | On |
| Destruction | On |
| Show who killed whom | On |
| Name tags | Off (also the **Names** button) |
| Time of day and weather | On (your own time and weather come back when you unload) |
| Night vision | Off. Green / White / Bright: the camera's brightness turned up on your screen only, with a light green or white tint (Bright: no tint). Also the **NVG** button; the slider above it sets how bright |
| Doors and gates | On (doors go back as they were when you unload) |
| Shot and grenade paths | Off (also the **Paths** button) |
