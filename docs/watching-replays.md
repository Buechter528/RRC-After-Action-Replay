# Watching a replay

[← Back to the front page](../README.md)

## Opening the replay screen

Type `#aar` in chat. **Home** (keyboard) or **View / Create** (controller) leaves it again; the replay
keeps running in the background.

The replay is drawn only on your own screen. Other players never see the stand-in soldiers and
vehicles, so you can review an operation while others keep playing.

## Getting a recording

Open **Files** in the top bar. It has two sides.

### Server (Game Masters and admins)

Lists the recordings on the server you're connected to, numbered as in `#aar get` (so `#aarrec rename 3 Op Thunder` renames number 3). Press **Refresh** if the list is empty.

- **Watch:** click a recording. It downloads in small pieces into memory only. You can see how far
  it is as a percentage on its row, in the top bar and on the line at the bottom of Files. When it
  has arrived it says **Ready** and puts a line in your chat (plus a game hint, if you have hints on). It doesn't
  open by itself: click it again to open it. Nothing is saved: it is gone when you leave the server
  or the game. Works on PC, Xbox and PlayStation.
- **Save** (PC only): keeps a copy in your profile folder, under **This PC**.
- **Delete** (server admins only): press it, then **Sure?** within 4 seconds. Deletes it on the
  server for everyone.

Picked the wrong one? **Stop download** appears in the top bar while a Watch or Save is running.
It stops straight away and keeps nothing of it.

Chat works too: `#aar watch latest`, `#aar watch 3`, `#aar get latest` (save), `#aar get status`, `#aar get stop`.

### This PC

Recordings in your own `profile/RRC_AAR` folder (saved ones, ones you copied in, and ones recorded in
a local session), plus the one you're watching from the server, numbered as in `#aar list` (for `#aar load`, `#aar rename`). Click one to load it. **Delete** asks
for **Sure?** first.

To watch a saved file you copied in by hand, put it in
`Documents\My Games\ArmaReforger\profile\RRC_AAR\` and start a Game Master session on the same map.

## The replay screen

### Bottom bar
- **Time and timeline.** Click or drag to jump. Marks show kills (red), combat (orange) and vehicles (blue).
- **Camera:** Free, 3rd, POV, Lock, and **POV: Own / Invis / Helmet / Gun** (which first-person view; press for the next).
- **Playback:** −30, −10, Play / Pause, +10, +30, and speed − / +.
- **Show:** Tracers, Names (name tags), Paths (shot lines and grenade arcs), Anim (walking animations), **NVG** (night vision: Bright, Green, White, Red; see below), **Sky** (the recorded time of day and weather on or off: switch it off to use your own, which you can change in Game Master, say for daylight photos of a night op).
- **Unload** removes the replay.

### Units (left)
- Click a name for 3rd person on that unit, **POV** for first person.
- Holding **3rd** for half a second locks the camera angle as the unit turns (**Lock**).
- **Players / All** shows AI too. **Sort** cycles list order, name, side and kills.
- **Search** filters by name (needs a keyboard).
- `<` folds the panel away; the tab brings it back.

### Events (right)
- Every kill (with weapon and distance, and friendly fire), vehicle event and combat event.
- Filters: All, Kills, Combat, Vehicles.
- Click an event to jump 4 seconds before it and follow that unit. **Back** returns to where you were.

### First-person views
- **Own:** the soldier's view, with body, gun and scopes.
- **Invis:** the view from the head, with the soldier hidden.
- **Helmet:** a camera on the side of the helmet, like a helmet cam: it turns and tilts with the head (the soldier shows).
- **Gun:** a camera on the side of the rifle, locked to it, looking along it.

With **Helmet** or **Gun**, a small panel above the POV button sets the camera: **Up**, **Fwd** and
**Side** (2 cm per press), **FOV** (5 degrees per press) and **Reset**. Helmet and Gun keep their own
settings between sessions.

### Night vision

Night operations can be too dark to follow. The **NVG** button cycles:
- **Bright**: brighter, normal colours
- **Green**, **White**, **Red**: brighter, with a goggle colour over the whole view (White is slightly blue)
- **Off**: normal

How bright: the **- Brightness +** slider that appears above NVG while night vision is on. x1 is normal (x0.1 to x8). Day and night each keep their own setting, so a night replay and a day replay both start looking right.

Only your own screen changes. It is kept between sessions (Settings → Night vision).

### Other buttons (top bar)
- **Settings:** what gets recorded and how the replay looks ([Settings](settings.md)). Includes a
  **Menu size** slider for anything from 1080p to 4K.
- **Keys:** every control, for keyboard and controller ([Controls](controls.md)).
- **Console:** type any `#aar` command without the `#aar` ([Commands](commands.md)).

### Clean footage

**H**, **Delete** or **Insert** (keyboard), or **Y / Triangle** (controller), hides every panel for
screenshots and clips. Press again to bring them back.
