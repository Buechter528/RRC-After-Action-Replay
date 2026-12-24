# FAQ and troubleshooting

[← Back to the front page](../README.md)

### Can other players see the replay?
No. The stand-in soldiers and vehicles exist only on the screen of the person watching. Everyone else
on the server keeps playing as normal.

### Does recording start by itself?
No. An admin or Game Master has to type `#aarrec start`. A recording that is running when the
mission ends is saved automatically.

### Who can watch recordings from the server?
Game Masters and server admins. Everyone else is told no by the server.

### Can console players watch?
Yes, with **Watch** (Files → Server). The recording is kept in memory only, never saved, and is gone
when they leave the server. Consoles can't **Save**. Watching is capped at 80 MB on console, so split
long operations with **New file every**.

### The Server list in Files is empty
Press **Refresh**. If it still says nothing, check you're Game Master or admin, and that the server has
recordings (they're in its profile folder under `RRC_AAR`).

### "The server is already sending 2 recordings"
The server sends at most two at once to keep it smooth. Try again in a little while.

### How do I know a Watch is still downloading?
Its row in Files → Server shows the percentage, and so do the top bar and the line at the bottom of
Files. When it's done it says **Ready**; outside the replay screen you get a game hint. Click it to open it.

### How long does a Watch take?
It depends on the file size and the server's download speed setting. For example, a 66.7 MB recording
took about 7–8 minutes on Fast. Normal takes about twice as long. Split long operations with
"New file every" so each part is ready sooner.

### A Watch stopped part way
Watching stops past 80 MB on console (150 MB on PC), or if you leave the server. Use a shorter
recording, or Save it on a PC.

### How do I delete old recordings?
In game: Files → Server → **Delete**, then **Sure?** (server admins only). Automatically: dedicated servers
delete recordings older than 30 days by default; a server admin can change that in Settings or with
`#aarrec set keepdays 30` (0 = never). Or delete the files in the server's `profile/RRC_AAR` folder.

### The replay looks wrong for something from another mod
The replay copes with most modded vehicles, weapons and gear, but not all. Run `#aar coverage` with the
mods loaded to see what's covered, and send me the result with a description of what looked wrong.

### The controller doesn't respond
Make sure the game sees it as a controller (it moves the normal Game Master camera). On a PC with a
PlayStation controller, Steam Input can help. `#aar padtest`, a few button presses, then `#aar padtest`
again writes what the replay saw to the log.

### The time of day doesn't change in the replay
Recordings made with 0.30.5 or later catch a Game Master changing the time straight away, and the
replay jumps to it. Older recordings only noted the clock every 30 seconds, so a time change shows
late, as a fast sweep.

### It's too dark to see anything
Use the **NVG** button. Only your screen changes. Still too dark or too
bright: use the **- Brightness +** slider above NVG.

### I spawned in while a replay was loaded
The replay unloads itself and closes when you go into your own soldier, so you can play. Load it again
from `#aar` when you're back in Game Master.

### I have hints switched off and missed "ready"
The ready message is also written in your chat.

### My log is full of RRC AAR lines
Debug mode is probably on. Type `#aar debug off`.

### How do I report a bug?
Contact **@buechter528** on Discord. Say what happened, what you expected and the mod version. If you
can, type `#aar debug on`, make it happen again and send the debug log from `profile/RRC_AAR/debug/`.
