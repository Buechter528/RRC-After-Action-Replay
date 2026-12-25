# Changelog

[← Back to the front page](README.md) · [Full developer history](docs/history.md)

## 1.0.0
- **First public release.** Same mod as 0.33.5, now public on the Workshop. The in-game "recording started" message now shows the version (v1.0.0).

## 0.33.5
- Republish of 0.33.4: same mod, no change in game. (Its in-game "recording started" message read v0.33.4.)

## 0.33.4
- "Delete recordings after" now defaults to **30 days on a dedicated server**, so a server doesn't fill its disk. On a PC it stays **Never**, because the same folder holds your own saved downloads. A server that already saved this setting keeps its value (`#aarrec set keepdays 30` to change it).

## 0.33.3
- **Sky button** (bottom right): the recorded time of day and weather on or off. Off gives you your own session's time and weather, which you can change in Game Master (shoot a night op in daylight). Same as the "Time of day and weather" setting.
- **Fixed:** replays now show the recorded time of day. Before, only the weather and wind came through and the clock stayed at your session's time. Works for old recordings too.
- Night vision and weather code moved into its own file (no change in game).

## 0.33.2
- **Controls tab:** change the replay's keys in Settings > Controls > RRC After Action Replay. The Keys panel in the replay shows your own bindings.
- **Freeze soldiers when paused** (setting, on): paused, every soldier holds perfectly still, no breathing sway. Good for screenshots. Also `#aar freeze on/off`.
- **No breathing** (setting, on): no breathing or voices from soldiers while paused, and the dead are always quiet. Also `#aar quiet on/off`.
- **Detail: Ultra** (recording setting): soldiers recorded 20 times a second instead of 10, for smoother aim and gunplay. Bigger files and slower downloads.
- `#aar` and the replay menu are now **Game Masters and admins only**. Anyone else gets a short message and nothing of the replay runs for them; if the rights go while watching, the replay unloads.
- Slow replays are logged (debug off too) with where the time goes, to track down lag in big recordings.

## 0.32.8
- Console: Enter now runs the command in the released game (it only worked in Workbench).
- Home in Game Master, with a replay loaded, opens the replay screen again.
- Fixed: items carried in pockets (a map put away, the rappel kit's parts) showed on the ground at the soldier's feet.
- Watching on a server: gadgets the kit didn't have show in the hand (they used to float or drop).
- Rappelling: the soldier stays on the rope while going up or down (less bouncing).

## 0.32.5
- Rappelling, fast-roping and ladders: the stand-in now follows the recording straight up or down (it used to wait at the top, then jump).
- Fixed: watching on a server, a gadget the kit didn't have could float in the air above the soldier. It now shows in his hand.
- Fixed: typing in the Console also showed a typing cursor in the unit search box.

## 0.32.4
- Tools in the left hand (map, compass, E-tool...) now play the real hold animation. The stand-in puts its rifle on its back first, as the game does.
- Fixed: a map (or other gadget) could stay stuck in the hand while running or aiming.
- Fixed: put-away gadgets could fall to the ground in the replay.

## 0.32.3
- POV styles Own / Invis (was Head) / Helmet (new: camera on the side of the helmet, turns and tilts with the head) and Gun camera (now locked to the gun): panel above POV for position (Up / Fwd / Side), FOV and Reset.
- Stop download button in the top bar (and `#aar get stop`).

## 0.32.2
- NVG: Bright, Green, White (slightly blue) and Red. The colours cover the whole view, not just the lights.
- Brightness slider: x1 is normal (x0.1 to x8). Day and night keep separate settings.

## 0.30.6
- Night vision now turns the camera's brightness up (the 0.30.5 version only tinted the screen). Green, White and Red use the game's own night-vision filter (black-and-white, coloured, with grain); Bright just brightens. Brightness slider above NVG.
- Spawning into your own soldier with a replay loaded unloads it and closes the replay screen (you were stuck).
- Files shows each recording's number (the one the rename commands take) and is wide enough for whole names.

## 0.30.5
- Recording names: `#aarrec start <name>`, `#aarrec name <name>`, `#aarrec rename <number> <name>`, `#aar rename <number> <name>`. The date and time stay at the front of the file name.
- "Ready" is also written in your chat (for players with hints switched off).
- **NVG** button (first version).
- A Game Master changing the time of day is recorded at once and replayed as a jump (new recordings).

## 0.30.4
- Quieter logs: detail lines only with `#aar debug on`; the normal log keeps recordings, downloads, deletions, warnings and errors.
- New setting **Delete recordings after** (Never by default; 7 to 90 days; server admins only) and `#aarrec cleanup`.
- Watch and Save show progress in % and no longer open by themselves: they say **Ready** (and a hint appears outside the replay screen); click to open.
- Connected to a server, the **Recording** column of Settings shows and changes the server's settings (Game Masters and admins, checked and logged by the server).

## 0.30.3
- Controller: A no longer opens the unit search box.

## 0.30.2
- Files → Server → **Delete** for server admins (refused while recording or sending, logged on the server). **Save** has its own button.

## 0.30.1
- Controller: the sticks fly the camera while the menu is open too; the menu frame moves with the D-pad.
- Bottom bar shows and switches the first-person view (**POV: Own / Head / Gun**).

## 0.30.0
- **Watch** server recordings without saving them (memory only, works on Xbox and PlayStation).
- Files → **This PC / Server**, with Watch and Save.
- Server downloads are Game Masters and admins only; consoles can't Save; at most 2 downloads at once.

## 0.29.x
- Xbox and PlayStation controller support: Game Master's camera controls, replay buttons, menu navigation like the game's own menus, a controller page in Keys, `#aar padtest`.

## 0.28.x
- New replay screen: top bar, units and events panels, bottom bar with timeline marks, camera modes and playback.
- Settings in two columns, **Menu size** slider (70 to 130 %), Keys panel restyled, Unload on the bottom bar.
- Gear fitted to gear (pouches, plates, NVGs, holsters) shows on the right part of the soldier.
- Modded helicopter rotors turn the right way; drone propellers spin.
- Emplacements and mortar pits, static weapon fire and sound, TOW and other missile launch sounds.
