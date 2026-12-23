# Full change history

[← Back to the front page](../README.md)

The developer notes for every version since v0.3, as kept in the mod's own README. For a short player-facing list see the [Changelog](../CHANGELOG.md).


## Sound (v0.3.0)
Every shot now records which weapon fired it. On playback that weapon's own shot sound plays at the muzzle (only while playing at x2 speed or slower). `#aar sound off` / `#aar sound on`. **Old recordings have no weapon info, so they stay silent; record a new one.** Modded weapons work the same way, as long as that mod is loaded.

## Gear (v0.3.2)
The recorder now logs what each soldier wears (uniform, vest, helmet, backpack, modded gear...) every 5 s and writes it when it changes. Stand-ins swap the default kit for the recorded one, if that gear's mod is loaded. `#aar gear off|on`. **Needs a new recording**; old ones keep the default kit.

Weapons (v0.3.6): the weapon in each soldier's hands (and its slot) is recorded when it changes, and the stand-in swaps its rifle for it. Needs a new recording. Same `#aar gear off|report` commands.

v0.3.7: all weapon slots are recorded (plus which one is in hand) and the stand-in is kitted the same way; gear and weapons are re-applied live when they change during the recording (arsenal swaps). Needs a new recording.

v0.3.9: objects placed with the editor (arsenal boxes, static weapons, props) are recorded - those already there when recording starts, plus anything placed/removed during it - and shown in the replay at the right times (skipped if the same object already stands there). Cars/helicopters are still only recorded once someone gets in. Aim-down-sights now also sets the ADS input. Needs a new recording.

v0.3.10: every editor-placed vehicle (cars, helicopters, static weapons) is tracked from the moment it exists, empty or not, and removed in the replay when it was deleted.

v0.3.11 (experiment): vehicle steering is recorded and applied to the vehicle stand-ins (`#aar vehanim off` to disable). Wheel spin / turrets / doors are not done yet.

## Standalone menu (v0.4.0)
`#aar menu` opens the same controls as their own game menu (not an editor mode, so nothing from Game Master / Admin / Vision is touched). Home or the Hide button leaves the menu; the replay and camera keep running. The old overlay (`#aar`) still works.

One-time Workbench setup:
1. Copy the files in (adds `Scripts/Game/RRC_AAR/RRC_AAR_Menu.c` and `UI/layouts/RRC_AAR/RRC_AAR_Menu.layout`), let Workbench register them.
2. Resource Browser: find `Configs/System/chimeraMenus.conf` (ArmaReforger data), right-click, Override in the RRC_AAR addon.
3. Open the override and add one MenuPreset: Name `RRC_AAR_Menu` (must match the enum exactly), Layout = `RRC_AAR_Menu.layout`, Class `RRC_AAR_Menu`, ActionContext = copy it from a simple existing preset in the same file.
4. F7, Play, `#aar menu`.

## Replay screen (v0.4.6)
`#aar menu` is now a full replay screen: units on the left, event log on the right (kills, unconscious, vehicles in/out, "opened fire"; click one to jump 4 s before it and follow that unit), timeline and buttons at the bottom. In the menu the camera is driven by the mod itself, so Game Master input is never involved:
- Free cam: drag in the view to look, W/A/S/D move, Q/E down/up, Shift = 4x faster, mouse wheel = speed.
- 3rd person: drag in the view to swing around, W/A/S/D/Q/E and the wheel also orbit and zoom (no End key needed).
Home or "Leave" closes the menu; the replay keeps running and the Game Master camera comes back.

H, Insert or Delete (in the replay screen) hide every panel but keeps you in the view, so mouse look, W/A/S/D flying and playback keep working for clean footage. Press Insert again to bring the panels back.

## Crew in vehicles (v0.5.0)
Recordings now note which seat each person is in (a 12th field on the S lines; older recordings still load but show nobody in vehicles). On playback people are put into their seats on the vehicle stand-in. `#aar crew off` goes back to showing nobody inside vehicles; `#aar crew on` turns it back on. You need a NEW recording made with this version to see crew.

## v0.5.1
- Recordings now store each person's head and body (I lines), and playback applies them, so a stand-in keeps its own face when it is respawned (e.g. when it climbs into a vehicle).
- ADS / weapon raise also go through the character input each frame (SetWeaponADS / SetRaiseWeapon).
- Vehicle ground snap ignores the vehicle's own parts. `#aar veh` prints numbers for each vehicle stand-in (height, bounds, ground below, gap) for tracking down floating vehicles.

## v0.5.2 - replay screen free cam controls (like Game Master)
Right mouse drag in the view = look. W/A/S/D or the arrow keys move, Q / Space / Page Up go up, Z / E / Page Down go down, Shift = faster, mouse wheel = zoom (slides along the view direction), Ctrl + wheel = fly speed. In 3rd person, right-drag swings around the unit and the wheel zooms.

## v0.5.4
- Free cam: Z also goes down (Q / Z / Page Down).
- (Chat inside the replay screen was tried and removed in v0.5.7: press Home to go back to Game Master to type commands.)
- Vehicle stand-ins are put on the ground using the visible bottom of their wheels (falls back to the old bounding-box method). `#aar veh` now also lists each wheel (hub height, radius).

## v0.5.7
Free cam keys: Q, Space or Page Up = up; Z, E or Page Down = down. Chat removed from the replay screen (Home goes back to Game Master). Wheel bone lookup for the vehicle ground snap now matches bones whose name contains the wheel name; `#aar veh` lists the wheel-like bone names if none match.

## v0.6.0 - vehicles
Vehicle stand-ins now look and act like the real thing:
- Sit at their recorded height (the wheel physics is switched off on the stand-in; it used to lift it about 1 m).
- Tyres (separate child objects) roll with the distance driven, the front pair steers, and each wheel follows the ground under it.
- The driver's hands follow the steering wheel; feet follow throttle / brake / clutch; gear changes play the shift animation; the pulled handbrake plays the lever pull.
- Lights: headlights, tail, brake, reverse, high beam and turn signals, as recorded.

The recorder saves lights, gear, handbrake, throttle, brake and clutch in each `W` line (also when a parked vehicle only changes a control). Older recordings still play, without lights / gears.

Replay screen keys: Space = play / pause. In 3rd person Q / Z move the camera straight up / down; the up/down arrows tilt.

Vehicle commands:
- `#aar veh` - report for every vehicle stand-in (height, wheels, animation graph, tyres, driver, recorded controls)
- `#aar veh lift 0.1` - raise / lower all vehicle stand-ins
- `#aar veh wheels on|off` - wheel movement by the replay
- `#aar veh steer 30` - front wheel angle at full lock (negative flips it)
- `#aar veh spin flip` - reverse the rolling direction
- `#aar veh animator on|off` - the vehicle's own animation graph (keep on: the driver's animations need it)
- `#aar vehanim on` - old experiment, turns the wheel physics on (makes vehicles float)

Known: wheel spin speed can look off at speed.

## v0.6.1 - soldier actions
Acted out by the stand-ins during normal playback (forward, 2x speed or slower; skipped when you jump around):
- Reload: the game's reload with a fresh copy of the magazine in the gun.
- Medical (bandage, tourniquet, morphine, ...): the recorder saves the game's own animation settings (same animation, same body part, how long it took). The replay puts a copy of the item in the stand-in's hand and plays it for the recorded time.
- Grenades: the throw animation plays (held as long as it was held); the live grenade it lets go of is removed at once. The recorder follows the real grenade's flight 20x a second; the replay flies a harmless copy along that path (explosion effect: next item on the list).
- Getting in / out of vehicles: the game's own animation when the soldier is standing next to the vehicle.

Replay stand-ins can no longer be damaged (nothing in a replay can kill them).

New recording lines: `A` (action), `R` / `J` / `B` (grenade thrown / flying / gone).

Commands:
- `#aar act` - the last 12 actions acted out, and how each one went
- `#aar act on|off` - acting out reloads / items / throws
- `#aar act getin on|off` - animated get in / out

## v0.6.2 - smoothing
- Recording: soldiers 10 times a second, vehicles 20, written only on change (living soldiers at least every 0.5 s). Older recordings still load.
- Playback follows a smooth curve through the samples (position, facing, aim, vehicle tilt, steering, pedals).
- Vehicle stand-ins are only teleported for jumps over 5 m, so the seated crew is not reset every frame. `#aar veh move teleport` / `#aar veh move smooth` compares the two.
- Soldiers glide back onto their path (0.35 s) instead of jumping, including after getting out of a vehicle.
- Wheel spin is unchanged. Optional per-frame cap: `#aar veh spinmax 30`.

## v0.7.0 - engine sound, explosions, tracers
Needs a new recording for engine sound.
- Vehicles record engine on/off, rpm and the signals their sound reacts to; the replay feeds them to the stand-in (plays up to x2 speed). `#aar veh sound` prints what it has.
- Grenades use their own explosion particles and sound where they went off. No damage.
- Tracers are streaks that fly from muzzle to hit (red for US, green for others).

## v0.8.0 - injuries
Needs a new recording.
- Recorded per body part: hurt, bleeding, tourniquet, plus blood level.
- Playback: blood on clothes, a tag above injured stand-ins (within 150 m), UNCON / BLEEDING / WIA in the unit list, and event log entries.
- `#aar wounds off|on` hides the tags and blood. Tags also hide in the clean view (Insert).
- Also fixed: a second recording in the same session now saves gear and weapons again.

## v0.9.0 - vehicle wrecks
Needs a new recording.
- A destroyed vehicle turns into its wreck at the moment it happened, with the explosion, and shows in the event log.
- Jumping back before that moment brings the intact vehicle back.
- Buildings are not done yet.

## v0.9.1 - fire, rockets, wreck fix
Needs a new recording for fire and rockets.
- Burning and smoking parts are recorded and shown with the game's effects.
- Rockets (LAW, RPG) are followed: a streak in flight and an explosion at the impact.
- Wreck models are looked for on every hit zone and in the vehicle prefab.

## v0.9.2 - wrecks and fire fix
Needs a new recording for wrecks.
- The recorder writes down how each part of a destroyed vehicle looks; the replay copies it.
- Fixed: recorded fire and smoke never showed.

## v0.10.0 - building collapses
Needs a new recording. New file: RRC_AAR_Buildings.c.
- Records buildings that collapse, including ones that fell earlier in the same session.
- Replay shows the building standing, its collapse, dust, sound and ruin. Scrubbing back and unloading restore it.
- Not covered yet: walls, fences, windows and other partial damage.

## v0.10.1 - Game Master lightning
Needs a new recording. New file: RRC_AAR_Lightning.c.
- Records lightning strikes; the replay repeats the sky flashes, bolt, particles and sound without any damage.

## v0.11.0 - walls, fences, windows
Needs a new recording. New file: RRC_AAR_Damage.c.
- Records every breakable object that takes damage (walls, fences, windows, props) and each change in how it looks.
- Replay changes the object the same way, with its break dust, debris and sound when played through; scrubbing back and unloading restore it.
- Not covered: trees and bushes, and glass that shatters piece by piece (it shows whole or gone).

## v0.12.0 - settings menu
New file: RRC_AAR_Settings.c. Settings are kept in profile/RRC_AAR/settings.txt.
- Settings button in the replay menu.
- Recording: soldiers, vehicles, shots, grenades and rockets, injuries, uniforms, destruction, Game Master objects on/off; detail high/normal/low; new file every 15/30/45/60 min; stop after 30 min to 3 h. Used from the next recording.
- Replay: sounds, tracers, injury tags, destruction on/off, applied at once.
- Keys button in the replay menu: a list of every key and mouse control.
- Server chat: #aarrec settings, #aarrec set <setting> <value> (for example #aarrec set detail low, #aarrec set split 30).

## v0.12.1 - aiming down sights
New file: RRC_AAR_Aim.c. No new recording needed.
- Stand-ins get their ADS wish inside the game's own ADS step, so they bring the sights to the eye.
- If it still fails, the log says what blocked it ("ADS wanted but not aiming ...").
- POV while aiming: view from the eyes along the recorded aim, zoomed like the sights; scopes show their own reticle; the stand-in's gun is hidden meanwhile.
- v0.12.3/4: stand-ins shoulder and aim down sights (animation switch). POV through a scope uses its own camera and the game's own scope screen (lens ring, reticle).

## v0.18 - explosives, gadgets, debug mode
Needs a new recording.
- Placed mines and charges (`PL` / `PX` lines): the placing animation, the object until it goes off or is picked up, and the explosion, also for mines driven over or shot. Mines already in place when the recording starts are found too.
- Every explosion is recorded (`EX` lines).
- Gadgets in hand (detonator and others, `Q` lines).
- Underbarrel grenade launchers: the right barrel, the right round (flares, smoke) and the reload.
- `#aar debug on|off`: debug mode (see above).

## v0.19 - AI, kills, name tags
- AI shots are recorded like player shots (the game only reports player shots, so rounds are counted from the magazine), launchers included. Needs a new recording.
- Stand-ins of AI soldiers have the AI switched off, so they no longer wander or holster.
- Who killed whom (`KL` lines): killer, weapon, vehicle and distance in the event log, "FRIENDLY FIRE" when the killer was on the same side. Settings "Who killed whom" / "Show who killed whom".
- Name tags (Names button, setting "Name tags").
- Units far from the camera rest to save performance (`#aar tune sleep`).
- Leaving the replay gives the Game Master camera back; weapons dropped by the dead are cleared when scrubbing back or unloading.

## v0.20 - vehicle weapons
Needs a new recording.
- Turret aim, ring and gun (`TU` lines) for the LAV, Humvee and helicopter door guns.
- Every turret round and rocket pod shot, from the end of the barrel, with where it landed (extra fields on `F` lines).
- Replay: the stand-in vehicle fires its own gun (LAV cannon, coax and smoke launcher, M2, door guns) with real sound, tracers, impacts, smoke and damage. If a turret won't fire, it falls back to the recorded sound, and the debug log says why.
- Rocket pods: the rocket's model and smoke trail along the recorded flight, then its explosion.
- v0.20.7: the LAV hatch (and other doors) go back to how they were after getting in or out.
- v0.20.9: time of day and weather (`WX` lines): the replay shows the recorded clock, weather and wind on your PC only. Setting "Time of day and weather" (recording and replay).
- v0.20.10: flashlights (`FL` lines): stand-ins switch theirs on and off as recorded, lens colour included. Setting "Flashlights". New file `RRC_AAR_Lights.c`. Vanilla Reforger has no night vision or lasers to record.
- v0.20.8: downloads (`#aar get`) are compressed (soldier, vehicle and turret lines send only what changed, about half the size) and use bigger pieces; new setting "Download speed (server)". Server and players need the same mod version.

## v0.21 - replay screen extras
- Players get an on-screen notice when recording starts or stops (setting "Tell players when recording starts / stops").
- Units panel: search box, Sort (list / name / side / kills), kill counts; `#aar find <name>`.
- Event log: Back button.
- Paths overlay: shot lines and grenade / rocket arcs of the last 10 s (Paths button, setting "Shot and grenade paths").
- LAV: the hatch closes behind the gunner, and the turret stays on the hull when he climbs out (v0.20.12-v0.20.17).
- Game Master gets its camera back whenever you leave the replay screen.
- Game Master's preview soldiers (asset browser) are no longer recorded.
- v0.21.2: shot paths drop under gravity (bullet speed assumed 850 m/s, `#aar tune pathspeed <m/s>`).
- v0.21.3: first person in a vehicle seat hides the head and uses the soldier's eyes and the game's first-person view angle; Game Master's placement circles are hidden while the replay screen is open; a stand-in whose gun was left without a magazine gets a fresh one; broken trees' falling tops are recorded (`TN` / `TR` / `TX` lines) and fall in the replay (new recording needed).
- v0.21.4-v0.21.8: broken trees play the game's break sound; climbing out of a hatch onto the hull (LAV) starts early by the measured climb time (kept per vehicle seat in `profile/RRC_AAR/climbout.txt`), so the soldier steps down as the recording walks off.
- v0.21.9: doors and gates (`DN` / `DR` lines, settings "Doors and gates"): the recorder notes every door within 15 m of a soldier and writes when it opens or closes; the replay opens and closes the real doors in the world (new recording needed). The climb-out no longer waits for the LAV hatch to finish closing.
- v0.22.0-v0.22.1: helicopter rotors turn in the replay at the recorded rotor speed (the game spins them in its flight simulation, which stand-ins don't run; works with older recordings). Game Master's "Create" list no longer opens on Space while the replay menu is open (`RRC_AAR_GMBlock.c`). The short glow line behind rockets only shows with tracers on and no rocket model.
- v0.22.2-v0.22.9: vehicle guns refill before they run dry and only fall back to the recorded sound after 3 bursts in a row don't fire (the UAZ PKM stopped after its first box). Scopes: the lens view like in game (scope body, zoomed lens, eye at the eyepiece, along the recorded aim, steadied, still when paused). Leaving the replay screen while aiming no longer leaves first person stuck. Command line in the replay screen.
- v0.23.0-v0.23.7: first-person views Own / Head / Gun (button next to POV). Scope defaults: eye 11 cm behind the eyepiece, steadied 300 ms; the scope's lens zoom is still not right (`tune scopepip 0` for the flat scope with the right zoom). Stopping: stand-ins look up to 1.5 s ahead for a recorded stop and stop their legs in time to coast onto the spot, never walked or slid back; they set off sooner after a stop.
- v0.24.0: bipods and resting the gun recorded (`DP` lines, setting "Bipods and resting the gun"; new recording needed): the stand-in's bipod opens and folds as recorded. Scope lens: the zoom and aim are now set on the world camera that draws the lens.
- v0.25.0: the game only rests a gun on a player's own key press, so stand-ins are put in the rested / on-the-bipod pose by hand (the animation's own switches) and their gun is moved where the game had moved it (recorded from v0.25.0). Scope lens looks at the spot the unit aimed at (it showed it a little high at short range), and zooms with the unit's recorded zoom level (`SZ` lines, setting "Scope zoom level"). Game Master's placement slots are now hidden out to 1.5 km and hidden again when the game shows them.
- v0.25.1: players can rest their guns again while recording (v0.25.0 broke it).
- v0.25.2: resting / mounting on stand-ins set aside: the game only rests a gun on a player's key press, and forcing the pose made them walk on the spot, so it is off (the bipod legs still open and fold). More kinds of Game Master slot hidden (found by prefab name too).
- v0.25.3: Game Master's area circles (refuel / support station range and the like) hidden while the replay screen is open.
- v0.25.4: fixed a dedicated server crash when a soldier started using a medical item while recording (the game's item-use details were unreadable for a modded item). On a dedicated server those details are no longer read, so stand-ins hold the medical item without its use animation in server recordings.
- v0.25.5 (from the first server test): helicopter rotors turn in server recordings (the server has no sound, so the rotor speed wasn't written; now it is asked for by name, and older recordings spin the rotor from the engine running). Shots are written along the round's own flight (a sniper shot was over a degree off). A soldier with his gun up who fires aims down his sights around the shot (the server didn't always know, e.g. modded scopes). Maps, rangefinders and compasses go into the stand-in's hands with the game's own "take gadget" step, and a copy that doesn't make it is removed instead of floating beside the soldier. Gun camera steadied. Shift + wheel sets the free camera speed.
- v0.25.6: a soldier's shot that wounded someone moments later is drawn straight at the one it hit (the server's record of a player's aim was up to 11 degrees off with a modded scope; works on older recordings). The round's own direction is now taken when within 30 degrees of the aim (10 was too tight). Helicopter sound: more of the helicopter's sound signals are asked for by name on a server, and older server recordings feed the scaled rotor speed to the sound.
- v0.25.7: third-person camera on someone in a fast vehicle no longer rubber-bands (the smoothing fell over 5 m behind a fast helicopter, snapped, and fell behind again). A stand-in whose death a medical mod turned into a knock-out (frozen, bleeding) is killed through its damage manager.
- v0.25.8: rocket launchers are also found by name (launcher / pod / M261 / M260): the UH-1 SharkNose's M261 rockets weren't recorded. The server log lists every armed part of each vehicle.
- v0.25.9: a shot drawn at the one it hit is raised by the drop, so it lands on him (it landed at his feet). A stand-in a medical mod won't let die is laid down instead of standing frozen. Smoke grenades smoke in the replay from the fuse until they burn out. Weapons fitted to a vehicle after it was first seen are written to the server log.
- v0.26.0: rockets from helicopters whose launchers the server can't see as weapons (UH-1 SharkNose M261) are caught in flight and followed to where they land. Camera lock (`#aar camlock`). Coverage check (`#aar coverage`).
- v0.26.1 (from the coverage check): mortars, recoilless guns and missile launchers on tripods or vehicles: the shot is counted when the loaded round leaves, and the round is followed in flight to where it lands. Vehicle parts broken (rotor blades, wheels, tyres, tracks) are recorded and broken the same way on the replay's vehicle (setting "Vehicle parts broken"). A map / rangefinder / compass the game won't put in a stand-in's hands is shown as a copy in its left hand. Locked camera button turns red.
- v0.26.2: Game Master emplacements (mortar pit, M2 nest) show in the replay even when the real one on the server was blown up; their gun is taken out once someone uses it, so it isn't shown twice. A turret gun the stand-in can't fire (M2 tripod, T-14 cannon) plays the gun's own shot sound and muzzle flash; cannon rounds burst where they land; short tracers stay visible a moment. TOW / Kornet missiles are caught in flight like the SharkNose rockets.
- v0.26.5: emplacement parts are placed one by one when the game leaves a Game Master composition empty; tank cannon rounds burst big enough to see far off; missiles get a launch sound found by their name.
- v0.26.6: emplacement parts are spawned from their own prefabs (round sandbags, the M2 on its tripod); a shot the stand-in can't fire itself shows a dust puff where it hit.
- v0.26.7: a stand-in caught on a vehicle (climbing out onto the T-14's turret) steps down once the recording walks away instead of jumping to the next seat; the TOW's launch sound is looked for on the launching vehicle and by the launcher's names.
- v0.26.8: a stand-in still in its seat (or its climb) 3.5 s after getting out while the recording walks away is put out on its spot.
- v0.26.9: that check is timed from the get-out request itself (the T-14 driver sits low, so the climb check let go too early).
- v0.27.0: the stuck stand-in is replaced by a fresh one on its spot (the game ignored the teleport out of the seat).
- v0.27.1: a seat whose get-out animation never starts is noticed after 1 s and from then on gets out without the animation.
- v0.27.2: tanks' road wheels / sprockets turn as they drive (and their track speed is fed to the model's animation where it has one); drones' propellers spin while they fly.
- v0.27.3: an item that someone picks up right after it appears (the drone controller out of its case) isn't also shown lying where it appeared; wheel / propeller parts are looked for on every vehicle, as bones or child parts.
- v0.28.0: new replay screen layout: top bar (Files, Settings, Keys, Console, Leave), units left and events right (both fold away), events filter (All / Kills / Combat / Vehicles) with coloured stripes, a dock with the time, a timeline marked with kills and vehicle get-ins, camera modes (Free / 3rd / POV / Lock), playback and on/off pills for Tracers / Names / Paths / Anim. The command line opens from Console; Unload moved into Files. Text is 14 px or larger at 1920x1080.
- v0.28.1: panels and buttons show in their real dark colours (they came out light grey); Settings is two columns, recording on the left and replay on the right, so it fits without scrolling.
- v0.28.2: text colours corrected the same way (dark text on amber buttons, grey labels); the 3rd-person camera strip hides while Files / Settings / Keys is open.
- v0.28.3: Settings > Replay > Menu size: a slider (70 to 130 %, drag or - / +) that makes the whole replay menu smaller or larger; kept in settings.txt (ruisize).
- v0.28.4: modded helicopters' rotors (AH-64, MH-60, CH-47) turn about the right axis; the log says where fitted gear parts end up (gear-on-gear check).
- v0.28.5: Keys and mouse panel in the Settings style: two columns, amber headings, each key in a box.
- v0.28.6: gear fitted to gear (pouches, plates, placards, NVGs, strobes, holsters, magazines) now hangs on the stand-in's vest / helmet / belt instead of being left at the map's corner.
- v0.28.7: Unload button on the dock, next to the time (still in Files too).
- v0.28.8: gear-on-gear hanging reworked: the part's own slot is used, with the gear itself as the last resort.
- v0.28.9: gear-on-gear parts go on the bone their recorded slot names, at the slot's offset (they were at the soldier's feet).
- v0.29.0: Xbox / PlayStation controller in the replay screen: Game Master's camera controls, replay buttons, a pointer for every menu button, a controller page in Keys, `#aar padtest`.
- v0.29.1: controller menu works like the game's menus (frame moves button to button, LB / RB switch parts) and returns to the camera after a press.
- v0.29.2: controller menu stays open after A (no B needed to keep going); folding Units / Events keeps the frame there.
- v0.30.0: Watch server recordings without saving (memory only, works on console), Files → This PC / Server with Watch and Save; server downloads now Game Masters / admins only, consoles can't Save, max 2 downloads at once.
- v0.30.1: controller: the sticks fly the camera while the menu is open too (no B needed after pressing POV / 3rd); the menu frame moves with the D-pad; the bottom bar shows and switches the first-person view (POV: Own / Head / Gun).
- v0.30.2: Files → Server → Delete for server admins (refused while recording / sending, logged on the server); Save has its own button.
- v0.30.3: controller: A no longer opens the unit search box (the text boxes are off while the controller is in use; typing needs a keyboard).
- v0.30.4: quieter logs (detail lines only with #aar debug on); "Delete recordings after" setting (Never by default, 7-90 days, server admins only) and #aarrec cleanup; connected to a server, the Recording column of Settings shows and changes the server's settings (Game Masters / admins, checked and logged on the server). Watch / Save show progress in % (row, top bar, Files line) and no longer open by themselves: "Ready" plus a hint outside the replay screen.
- v0.30.5: recording names (#aarrec start <name>, #aarrec name, #aarrec rename, #aar rename); "ready" also as a line in your own chat; NVG button (Off / Green / White / Bright); a Game Master's time change is recorded at once and shown as a jump (new recordings).
- v0.30.6: night vision turns the camera's exposure up (8x its own, #aar tune nvggain) instead of the midday trick that did nothing on a server; lighter tint; spawning into your soldier with a replay loaded unloads it and closes the replay screen (you were stuck). Files shows each recording's number (as used by #aar load / #aar rename on This PC and #aar get / #aarrec rename on Server) and is wide enough for whole names. Night vision brightness slider (- / +) above NVG while it's on, kept between sessions. #aar nvgscan writes the game's screen filters to profile/RRC_AAR/nvgscan.txt (for a real goggle filter next). NVG Green / White / Red use the game's own night-vision screen filter (black-and-white then coloured, with grain; white and red are copies in PostProcess/), Bright only the exposure.

- v0.32.2: NVG cycles Off / Bright / Green / White / Red: a brighter picture, with a goggle colour over the whole view for the three colours (PostProcess/RRC_AAR_NV_Tint_*.emat). Brightness slider above NVG: x0.1 to x8, x1 = normal; day and night each keep their own setting (the replay's clock decides which).
- v0.32.3: POV Own / Invis (head view, soldier hidden) / Helmet (camera on the side of the helmet, whole soldier shown) / Gun (now locked to the gun, no lag) camera: a panel above POV moves it (Up / Fwd / Side, 2 cm steps), FOV (5 degree steps) and Reset; kept between sessions. Stop download button in the top bar while a Watch / Save runs (also #aar get stop): nothing of it is kept.
- v0.32.4: tools in the left hand (map, compass, E-tool...) get the real hold animation (the stand-in puts its rifle on its back first, as the game does); a gadget copy no longer stays stuck in the hand when switching gadgets; put-away gadgets go back in the kit instead of falling to the ground.
- v0.32.5: Rappelling / fast-roping / ladders: the stand-in follows the recording straight up or down. Watching on a server, a gadget the kit lacked no longer floats above the soldier (shown in the hand). Console typing no longer shows a cursor in the unit search.
- v0.32.8: console Enter works in the released game; Home in Game Master reopens the replay screen; pocket items no longer show at the soldier's feet; server-watched gadgets show in the hand (no floating / dropping); rappelling stays on the rope (less bouncing).
- v0.33.1: Settings > Controls > RRC After Action Replay to change the replay's keys (the Keys panel shows your own bindings); #aar and the replay menu for Game Masters and admins only (anyone else is refused, the replay unloads if the rights go); Freeze soldiers when paused and No breathing (paused, dead) replay settings (#aar freeze / #aar quiet); Detail: Ultra (soldiers 20 times a second); slow replay frames logged with where the time went.
