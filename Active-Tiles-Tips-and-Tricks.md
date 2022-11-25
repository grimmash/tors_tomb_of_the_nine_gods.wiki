# Overview
There's a lot of rooms in the Tomb and it is a lot of work to remember how they all work. It's even more work to make sure that it "displays correctly" to the players. Monk's Active Tiles is a fantastic module to help automate and simplify a lot of the work and add some "visual flamboyance". In the content below, I'll explain some ways you might use Active Tiles with this module.

## Level 1: The Rotten Halls

<details>
<summary>2. Gallery of Tricksters</summary>
<br>
So, in this area I put some small lights (5 ft dim, 2.5 ft bright) in front of each statue and turned them all off. Then behind each statue, I put an invisible active tile that, when clicked by a GM, toggles the light. This allows you to easily replicate the "the oil basin matching the cube’s trickster god bursting into flame" just with a single click.
</details>

<details>
<summary>3. False Entrance</summary>
<br>
Once again, I like to use the numbered tiles as "click toggles" for the GM to activate things. This one does 4 things.

1. It changes the wall/door representing the false door, toggling the "State" and setting the "Type" to Secret.
2. It toggles the show/hide for the tile representing the false door, effectively closing the door.
3. It toggles the show/hide for the tile representing the gas (smokeLite.webm), starting the trap.
4. It starts the animation on the tile, showing it for everyone.
</details>

<details>
<summary>4A. First Puzzle Door</summary>
<br>
Once again, I use the numbered tile as a clickable trigger. All this one does is:

1. It shows the lightning tile (electricity_RAY_01.webm).
2. It starts the animation on the lightning tile.
3. It "waits for 4 seconds".
4. It hides the lightning tile.
</details>

<details>
<summary>4B. Second Puzzle Door</summary>
<br>
Now this one is really easy. I just have it pause the game, then toggle the show/hide of the pit trap. That's all.
</details>

<details>
<summary>5C. Floor Hatch</summary>
<br>
I have this setup so when I click the "5C" tile, it just toggles the show/hide for the grate being opened/closed.
</details>

<details>
<summary>6. Crystal Window</summary>
<br>
So, in this area I used the "6" tile as the GM clickable active tile. Upon being clicked it (1st) toggles the visibility of the "broken glass" tile, then (2nd) uses the Change Wall/Door to toggle the "State" and set "Type" to Secret. This way clicking the "6" tile will break/unbreak the glass and "open/close" the secret door. You can use this simple setup for MANY of the "stone block crushing" traps throughout the dungeon.
</details>

<details>
<summary>11. Gas Pocket</summary>
<br>
So, first off we have an active tile behind the door (fire_explosion_CIRCLE_02.webm) that triggers on a manual activation from any token. The actions this tile takes is simple, it plays its animation for everyone to see. We then make it so the secret door will trigger this tile when the door is opened. That's all there is to it.
</details>

<details>
<summary>13. Stone Skull</summary>
<br>
So, for this one I put some small tiles hidden where players can't see that would show/hide a small flame animation in each of the eyes and toggle the activation of a light source in the same location. This way clicking one tile turns on/off one eye (while also showing/hiding the flame) and another tile does the same to the second eye.
</details>

<details>
<summary>15. Wind Tunnel</summary>
<br>
For this one, I had multiple tiles toggling elements of the area. One tile would toggle the spinning fan, one would show and play the "wind animations", and another tile would reset it to the initial state.
</details>

<details>
<summary>16. Wongo's Tomb</summary>
<br>
In area 16, I put invisible tiles on each of the chests that would teleport any token within the area to the "locked inside the chests" area when manually activated. That's all and you don't even really need to do that unless you want to.
</details>

## Level 2: Dungeon of Deception

<details>
<summary>20. False Tomb</summary>
<br>
Okay, I did a lot more to this location than is probably needed. I have multiple active tiles hidden where players can't see.

* Tile A: This one controls the ceiling block, toggling the show/hide of that tile and the secret door.
* Tile B: This tile opens/closes the coffin by showing/hiding a different tile.
* Tile C: This tile shows/hides the "sunlight".
* Tile D: This tile shows/hides the coffin itself.
* Tile E: This tile moves the "falsetomb_trap_wine_01_10x7.jpg" tile (Tile F) into the room and shows it.
* Tile F: This tile, when manually activated by the GM, cycles through the different rounds of wine filling the room.
* Tile G: This tile moves the current image on Tile F to the next image.
* Tile H: This tile moves Tile F where the players can't see it and sets it back to it's initial image.

</details>

<details>
<summary>21. Zombie Door</summary>
<br>
I have two active tiles here for the GM to click. One will open/close the door toggle the visibility of the tile, the other will change the tile image to indicate if zombies are at the door or not.
</details>

## Level 3: Vault of Reflection

<details>
<summary>39. Golem Pit</summary>
<br>
For this area, I got a little fancy with how I set stuff up, even though it's not needed. I have it where double clicking a rotating statue does the following:

1. It shows a dialog to the GM only, asking if I want to rotate, with Yes Goto "yes" and No Goto "no"
2. There is a landing for "yes"
3. The tile is altered, setting "rotation" to "60"
4. There is a landing for "no" that stops when reached in code
5. The tile is altered, setting "rotation" to "0"

This gives you a popup dialog for you to have a statue rotate, then run it again to "spring back". Now, you could have it so it automatically returns back to 0 rotation after a set amount of time, but I wanted to account for the possibility of characters "not letting it rotate back".
</details>

<details>
<summary>43. Veils of Fear</summary>
<br>
I went overboard for this location and I would not recommend that anyone do the same unless you really want to. Each of the curtain tiles starts in a "closed" position. To be specific:

* "curtain_row3_b.png" is located at X: 1602 Y: 2466
* "curtain_row2_b.png" is located at X: 1701 Y: 2467
* "curtain_row1_b.png" is located at X: 1800 Y: 2471
* "curtain_row3_a.png" is located at X: 1600 Y: 2700
* "curtain_row2_a.png" is located at X: 1700 Y: 2700
* "curtain_row1_a.png" is located at X: 1800 Y: 2700

I have the walls setup like the image below

![](https://cdn.discordapp.com/attachments/937808474073612349/1045709508367892540/Screenshot_2022-11-25_093440.png)

I then have 6 clickable active tiles where the players can't see that each do the following (with the alter values changing depending on the curtain):

![](https://cdn.discordapp.com/attachments/937808474073612349/1045709867912003594/Screenshot_2022-11-25_093726.png)

This results in "opening curtain by sliding it aside". The "open" position for each of the curtains is as follows.

* OPEN "curtain_row3_b.png" is located at X: 1602 Y: 2366
* OPEN "curtain_row2_b.png" is located at X: 1702 Y: 2367
* OPEN "curtain_row1_b.png" is located at X: 1800 Y: 2371 (this one is in the image above for reference)
* OPEN "curtain_row3_a.png" is located at X: 1600 Y: 2800
* OPEN "curtain_row2_a.png" is located at X: 1700 Y: 2800
* OPEN "curtain_row1_a.png" is located at X: 1800 Y: 2800

If you actually chose to put this much effort into this room, you have my respect for making 6 active tiles so you can literally do nothing more than move curtains aside.

</details>

## Level 4: Chambers of Horror

## Level 5: Gears of Hate

## Level 6: Cradle of the Death God