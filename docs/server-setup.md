# Server setup

[← Back to the front page](../README.md)

## Installing

1. Add **RRC After Action Replay** from the Workshop to your server's mod list.
2. Restart the server.
3. Players who want to watch replays need the mod too (it is downloaded with the server's mod list).

Nothing else is needed: no config file, no external service. Recording never starts on its own.

## Who can do what

The server checks every request itself. Players only ask; the server says yes or no.

| | Everyone | Game Master | Server admin |
|---|:---:|:---:|:---:|
| Start / stop recording (`#aarrec start` / `stop`) | | ✓ | ✓ |
| Change recording settings (`#aarrec set ...`) | | ✓ | ✓ |
| List and Watch server recordings | | ✓ | ✓ |
| Save a server recording to their PC | | ✓ (PC) | ✓ (PC) |
| Delete server recordings (in game) | | | ✓ |
| Change "Delete recordings after" / run `#aarrec cleanup` | | | ✓ |

"Server admin" means the game's Administrator or Session Administrator role. In a local or hosted
session (not a dedicated server) the host can do everything.

## Recording

- `#aarrec start` starts recording, `#aarrec stop` saves and stops, `#aarrec status` shows how long it's been running.
- Name it after the operation: `#aarrec start Op Thunder` gives `2026-12-21_01-23-12_Op-Thunder.aar`. `#aarrec name Op Thunder` names one that is already running; `#aarrec rename <number> <name>` renames a saved one. The date and time always stay at the front, so the list stays in order and old-recording cleanup still works.
- The same commands work through RCON.
- The file is saved every 2 seconds while recording, so a server crash loses at most 2 seconds.
- When "Tell players start / stop" is on (default), every player gets a short notice when recording starts and stops.
- When the mission ends, a running recording is saved automatically.

## Where recordings are kept

In the server's profile folder, in a folder called **`RRC_AAR`**, as `.aar` files named by date, time and map:

```
profile/RRC_AAR/2026-12-20_23-50-54_GameMaster_Kunar.aar
```

On most hosting panels: **File Manager → profile → RRC_AAR**. You can download, copy or delete them
there like any other file.

## Disk space

A busy hour at High detail is roughly **80 MB**. Quiet periods are much smaller, because only moving
units are written. Very large operations (100 players and 150 AI in contact) can reach 350 MB an hour.

To keep it manageable:
- **New file every** (15 to 60 minutes) splits long operations into smaller files.
- **Stop recording after** (30 minutes to 3 hours) stops a recording someone forgot.
- **Detail** Normal or Low records less often.
- **Delete recordings after** (below) removes old recordings automatically.

## Deleting old recordings automatically

On a dedicated server, recordings older than **30 days** are deleted by default (since 0.33.4). On a PC
it is off (Never), because the same folder holds your own saved downloads. A server that saved its
settings before 0.33.4 keeps the value it had (usually Never). A server admin can change it in
Settings, or:

```
#aarrec set keepdays 30
```

Choices: 7, 14, 30, 60 or 90 days, or 0 for never. It runs when the mission starts, after every
recording is saved, and every 6 hours. `#aarrec cleanup` runs it straight away and says how many were
deleted.

It never deletes:
- the recording being made right now
- a recording being sent to a player
- any file whose name doesn't start with a date (so files you renamed are left alone)

Every deletion is written to the server log.

## Downloads and server load

When a player Watches or Saves a recording, the server sends it in small pieces, compressed to about
half its size:
- at most **2 downloads at once** on the whole server, and 1 per player
- at the **Download speed (server)** setting: Slow 18, Normal 36 or Fast 72 KB/s per download

A normal server sends far more than this in game traffic, so even Fast is light. If you ever see lag
during a download, set it to Slow: `#aarrec set dlspeed slow`.

**Real example:** a 66.7 MB recording took about 7–8 minutes to Watch on Fast. Normal takes about
twice as long, and Slow about four times as long. Smaller files (use "New file every") are ready sooner.

## Logs

The mod keeps the server log quiet. It writes:
- recording started, saved, new file, time limit reached
- downloads (who, which recording, finished), refused requests
- every deletion, by hand or automatic, and who did it
- warnings and errors

`#aar debug on` adds every detail line plus a separate debug file (`profile/RRC_AAR/debug/`), for
tracking down a problem. It stays on across restarts until `#aar debug off`. Debug mode is per
machine: switching it on on your PC doesn't switch it on for the server.
