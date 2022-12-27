This section is for miscelaneous ideas and improvements for possible Oracles Redux hacks. A lot of these ideas have already been discussed in the [romhacking.net forums thread](https://www.romhacking.net/forum/index.php?topic=33200.20).

 
### VWF font in both, Oracles and Seasons
This [has been started](https://github.com/Drenn1/oracles-disasm/tree/vwf/text), but is incomplete and buggy right now. A VWF-optimized script for Seasons is found [here](https://github.com/d0k3/oracles-disasm/commit/47303dec126aeff8f73a5458eac2af598b68d1b8).
 
### Add some way to teleport to dungeon entrance
Same as the Ocarina in ALttP, some way of teleporting to the dungeon entrance (when inside a dungeon) would be nice. Storm seeds could be used for this, as these have no use inside a dungeon and would trigger teleports outside. Of course, not worth it if it's too much work, cause save->reset->reload does the same. 
 
### Add a tree in Goron mountains (Seasons)
You need to return to this area a lot, so it would be nice if there was a tree that we could teleport to. Other areas are more easily accessible than this one, so it would make sense in this area especially.
 -  **Remove the low health beep** - while the low health beep in general is very annoying, this idea is mainly for consistency with LA Redux.
 
### Allow to skip songs, time travel sequences, ...
More an issue of Ages than Seasons. The sequences (for playing the harp, for the actual time travel) are long and not skippable. Making these skippable would be a big improvement. Candidates are playing the harp, the time travel sequence, the season changing sequence, and the animal flute song.
 
### Enemies should drop bombchus (once you got them)
Bombchus, right now, can only be purchased at Syrup's shop for a price of 100 rupees. You'll also need to travel to her cottage, so you'll most likely end up not using bombchus at all. Same as bombs, enemies should drop bombchus. Also, a carrying capacity increase to 20 would make sense.
 
### Allow the animal flute to call each of the three companions
The animal flute could have a sub menu (comparable to the seeds bag), allowing you to choose. Some handling for the Natzu (Seasons) and Nuun (Ages) areas needs to be found, cause these areas' layout is based on your chosen animal companion. Maybe just base it on the current selected companion?

### Fix the awful mermaid suit controls (Ages)
The normal underwater control scheme for 2D Zelda games is DPAD->move slow, A Button->move fast, (B Button->item). It's the same in Ages *until* you get the mermaid suit. Then it's DPAD->move (underwater physics apply), A Button->item, B Button->resurface/change planes. I get why they did it (you need to be able to use items underwater), but there are ways to do this better. Suggestion: keep the controls normal in water surface and sideways areas. In underwater areas move (normal speed) with the DPAD (underwater physics apply) and use B for changing planes. Just don't force us to taptaptap through an entire dungeon.

### Improve the overworld map
Assume you're searching for a soft soil spot on the map. In the current, vanilla Oracles games that means moving the cursor over the map until you find one (shown as a small image in the corner of the screen). Now, assume the map had actual markers for stuff on it, like, for example, a green square for a soft soil spot. You'd no longer need to search it manually, you'd know where it is from one glance at the map. Maps with all the hotspots are found [here](https://gamefaqs.gamespot.com/gbc/472313-the-legend-of-zelda-oracle-of-ages/faqs) (search for jelly_soup's work).
 
### Make these transformation rings useful, fun, or at least less broken
There are several rings for transforming into an Octorock, a Moblin, 8-bit Link, a Subrosian, etc... in the game. However, transformations are poorly done. In transformed state, you can't do anything but walk (no swords, using items, swimming, etc). In some frames (like when leaving a room) you even turn back into the Link sprite. The best way to change this would be fully usable transformations, meaning no bugs, using items, swimming and all.
 
### Rework the item menu
Items should have a fixed place in the item screen (same as, f.e. in ALttP). It may also make sense to have some way of changing items without entering the item subscreen, f.e. via SELECT + DPAD.
 
### Allow to equip *all* rings in the current ring box at the same time
In the current state, you can only wear one ring at a time, and most players will just choose one (Heart ring lvl-2, for example), and stick with that for almost their whole playthrough. If you could actually equip 3 or 5 rings (with the upgraded ring boxes), that feature would be a lot more useful, and more fun. You could, for example, combine the Heart ring lvl-2, the Maple ring and the Gasha ring. To prevent cheating, bonuses (like damage, defense) should not stack, only using the bonus of the best equipped ring. Some thought needs to be put into handling combinations like the Attack ring lvl-3 with the Defense ring lvl-3 (will they neutralize each other, or will you get the best bonuses from both?).
 
### Additional secrets for game specific equipment
Some equipment items are specific to one of the two games, but it would actually be fun to have them in the other game. Candidates are: Long Hook, Cane of Somaria, Seed Shooter (Ages) and Hyper Slingshot, Magical Boomerang, Roc's Cape (Seasons). These could be brought over via additional secrets.
 
### Port over the 'triangle force' effect from LA
With all those rings in the Oracle's games, you can get quite overpowered. It would be nice if an overpowered hit (f.e. when hitting an enemy for more than 2x its hp) would create some visual effect, like the 'triangle force' effect (strong pushback and explosion on impact) in Link's Awakening DX. Note: this effect is also added in LADX when the red robe is worn.
 
### Add a boss rush cave
There's little to do once you are fully geared up in both games. A boss rush cave would allow to put all the new equipment to a test against those bosses.
