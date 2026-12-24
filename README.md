# RRC After Action Replay

An After Action Replay mod for **Arma Reforger**. Record your operations on a dedicated server, then
walk back through them in the game world: fly a free camera, follow any soldier in third person, or
see exactly what they saw.

Built for the **Regimental Reconnaissance Company (RRC)**, open to any unit.

> This repository holds the guide and documentation. The mod itself is on the Arma Reforger
> Workshop as **RRC After Action Replay**:
> [the Workshop page](https://reforger.armaplatform.com/workshop/6B1608179F3B3C10).

---

## What it does

**Records** (players and AI alike)
- Soldiers: movement, stance, aiming, aiming down sights, uniforms and gear (pouches, plates, helmets, NVGs)
- Vehicles and helicopters: crew, driving, lights, turrets, rotors, broken parts and wrecks
- Shots and tracers, grenades, rockets and missiles, mortars, static weapons and emplacements
- Kills (who killed whom, with weapon and distance), injuries and blood
- Building and wall destruction, doors and gates, flashlights
- Game Master objects, time of day and weather

**Plays back**
- Stand-in soldiers and vehicles act the operation out on the same map, with the game's own animations and sounds
- Free camera, 3rd person on any unit, or first person (own view, head only, or gun camera)
- Timeline with kill, combat and vehicle marks, an event log you can jump from, speed 0.25x to 16x
- Name tags, shot lines and grenade arcs
- **The replay is only on your screen.** Other players on the server never see it.

**Gets recordings to you**
- **Watch** a recording straight from the server, no saving needed. Made for Xbox and PlayStation as well as PC.
- **Save** a copy to keep (PC).
- Only Game Masters and admins can use the replay (`#aar`, the replay menu) or list and download recordings; only server admins can delete them.

**Controls**
- Mouse and keyboard, or an Xbox / PlayStation controller with Game Master's own camera controls

---

## Quick start

**Server owners:** add the mod to your server, then see [Server setup](docs/server-setup.md).

**Recording:** an admin or Game Master types `#aarrec start` in chat, and `#aarrec stop` when done.

**Watching:** as Game Master on the server, type `#aar`, open **Files → Server** and click a recording.
See [Watching a replay](docs/watching-replays.md).

---

## Documentation

| Page | What's in it |
|---|---|
| [Server setup](docs/server-setup.md) | Installing, who can do what, where recordings are kept, disk space, cleanup, logs |
| [Watching a replay](docs/watching-replays.md) | Getting a recording, the replay screen, cameras, timeline, units and events |
| [Controls](docs/controls.md) | Keyboard and mouse, Xbox and PlayStation controller |
| [Commands](docs/commands.md) | Every `#aarrec` and `#aar` chat command |
| [Settings](docs/settings.md) | What gets recorded, how the replay looks, server options |
| [FAQ and troubleshooting](docs/faq.md) | Common questions and fixes |
| [Changelog](CHANGELOG.md) | What changed in each version |

---

## Known limitations

- Tank tracks don't move in the replay (the tank drives, the tracks stay still).
- SAGE ejection seats aren't shown.
- Bipod resting and gun mounting are approximate.
- Tools in the left hand (map, compass, E-tool...): the hold animation plays when the item was already in the soldier's kit. When it wasn't (common when watching from a server), the item still shows in the hand, without the animation.
- Rappelling / fast-roping: the soldier follows the rope up and down, but can still bounce a little, and the rope itself doesn't show.
- Home also does Game Master's own Home action (the camera may jump). Rebind or unbind Game Master's Home key in the game's Controls settings if that bothers you.
- Typing (unit search, command line) needs a keyboard; on a controller everything else works.
- Watching from the server is capped at 80 MB on console (150 MB on PC). Split long operations into smaller files.

---

## Questions or bugs?

Contact me on Discord: **@buechter528**

When reporting a bug, it helps to say what happened, what you expected, the mod version (shown when a
recording starts) and, if you can, switch on `#aar debug on`, reproduce it and send the debug log
(`profile/RRC_AAR/debug/`).

---

Design inspired by the Drewski Replay Mod for Arma 3 (used with permission).
The mod is released under the Arma Public License (APL).
