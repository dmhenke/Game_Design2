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
| Shift+R (in help) | Start over with a new sloop (asks Y to confirm) |
| Shift+X (in help) | Owner only: reset the whole world and every captain |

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
- 12 pirate sloops (one per merchant) patrol and guard large home areas and fight anyone there, including merchants and navy. A lookout who spots you, or firing, raiding or fighting in their waters, calls them after a 6 to 12 second delay; attacking one directly brings it at once. They never leave their home waters (they break off at the edge), leave captains alone near a pirate haven, chase for up to 90 seconds, and always drop a chest of gold when sunk.
- Any ship may attack any other anywhere. Each port has one berth: the ship docked there holds it, and the harbor guns fire on whoever attacks it, rival captain or NPC.
- Lie low (tavern, 80g, -10 infamy): you leave the berth and hide in the harbor. Rivals and patrols cannot see you until you sail, steer, fire or light the lantern; infamy fades 4x faster, and wounded heal at the docked rate. Others may dock while you hide.
- Harbor favor (Favor counter): court one harbor at a time. Earn 1 favor per 20 gold of business there, or 10 favor per 100g bribe. At 100 favor, the captain with the most favor is patron: 10% of every other captain's business there, plus about 5g a minute and 4g per merchant in port while at sea. Your harbor is ringed on the chart and minimap.
- Upgrades scale with the hull they are fitted to (hull and hold +25% of class base per level, quarters +20%, guns +25% rounded, at least 1). Trade-in is 70% of the old ship's price.
- The sea wraps left to right: sail off the west edge and you appear on the east.
- A shared 16-minute day and night cycle. At night vision shrinks to your lantern; a lit lantern shows rivals where you are. Merchants and navy frigates carry lanterns and show from afar; escort cutters and pirates sail dark. Each port's lighthouse flashes every 8 seconds, so ports can be found at night.
- The sea holds 44 NPC ships: 7 merchant sloops, 5 trade brigs, 3 navy frigates, 17 escort cutters and 12 pirates.

## Running
`index.html` is a single file. It loads three.js 0.158 from cdn.jsdelivr.net, so it needs an internet connection. Shared saves and live multiplayer use the Claude artifact runtime (`db`, `room`, `user`). Opened anywhere else, it runs as a single-player game that saves to the browser.
