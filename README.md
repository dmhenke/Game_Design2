# Last Lantern

A persistent multiplayer pirate strategy game for up to 8 captains, played entirely on the keyboard, in an angled third-person 3D view (three.js).

## Controls
| Key | Action |
|---|---|
| W / S | Raise or lower sail |
| A / D | Steer |
| Q / E | Fire port or starboard broadside |
| L | Light or douse the lantern |
| F | Dock at a port or raid a village |
| R | Patch the hull with 5 timber |
| M / H | Chart / help |
| N | Compass to the nearest port (press again to pick a port type) |
| T | Chat with every captain |
| + / - | Camera closer or farther |

In port: W/S choose, Enter buy or build, B buy an upgrade outright, Backspace sell, P sell all plunder, Shift for x10, Tab to switch counters, Esc to cast off.

## Rules in brief
- Ports specialize in supplies (food, timber, shot, oil, plunder).
- Ship classes: Sloop, Brigantine, Frigate, Galleon, sold at shipyards and navy forts with a trade-in.
- Ten upgrades with three levels each (hull, sails, guns, hold, quarters, lantern, copper sheathing, long guns, spyglass, galley). Shipyards and forts sell them finished; elsewhere you build them with timber and gold. Some are only offered at certain port types.
- Sunk ships leave floating wreckage to salvage. Shallow water gives better odds (85% vs 45%) and 1.5x the loot. Wrecks drift away after 20 minutes.
- A sunk captain loses half their gold and all plunder into the wreck, then respawns at the nearest haven after 30 seconds.
- Raid villages (hamlet, town, settlement) and NPC ships (merchant sloop, trade brig, navy frigate). Merchants carry rich cargo but sail in convoys with escort cutters (one per sloop, two per brig); attacking any ship of a convoy makes the whole convoy fire back. They restock over real time.
- Crew casualties are partly wounded. Wounded heal back to duty at 1 per minute; each ship's surgeon (hire up to 3 at taverns, 150g, one berth each) adds another, and docking at a friendly port (any pirate haven, or any port while infamy is under 20) triples the rate.
- Merchants and their escorts sail port to port on seeded voyages, stopping 35 seconds at each port. Navy frigates patrol open water.
- 20 pirate sloops (one per merchant) patrol and guard large home areas. Firing, raiding or fighting in their waters calls them after a 6 to 12 second delay; attacking one directly brings it at once. They chase for up to 90 seconds, give up if you flee far enough, and always drop a chest of gold when sunk.
- Any ship may attack any other anywhere. A ship docked at a port holds that port, and the harbor guns fire on whoever attacks it.
- The sea wraps left to right: sail off the west edge and you appear on the east.
- A shared 16-minute day and night cycle. At night vision shrinks to your lantern; a lit lantern shows rivals where you are.

## Running
`index.html` is a single file. It loads three.js 0.158 from cdn.jsdelivr.net, so it needs an internet connection. Shared saves and live multiplayer use the Claude artifact runtime (`db`, `room`, `user`). Opened anywhere else, it runs as a single-player game that saves to the browser.
