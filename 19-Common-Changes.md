# Common changes

The kit plays like Doom with a few extras: kicks, grenades, screen shake, screen blood and more. This page is a
list of recipes for the changes people ask for most, such as turning those extras off. Each recipe says exactly
what to open and what to change.

## Before you start

Most recipes change a field on a prefab or a UI layout:

1. Find the file named in the recipe (for example `Prefabs/Player/Player.prefab`) in the Asset Browser and
   double-click it.
2. In the inspector, open the foldout named in the recipe (for example **ViewFeel**) and change the field.
3. Every copy of the prefab in every level follows, unless that copy has its own override
   (see [Prefabs](05-Prefabs)).

A few recipes change a line in a script. Double-click the script in the Asset Browser to open it in the script
editor, change the line, and save with **Ctrl+S**. The change applies to every level.

Every number used below is described in full on [Tune the feel](18-Tune-The-Feel).

## Quick list

| I want to... | Do this |
|---|---|
| [Remove grenades](#remove-grenades) | One script line, then hide the HUD counter |
| [Remove the kick](#remove-the-kick) | One script line |
| Change the kick or grenade key | **QuickActions** script on the Player prefab: **Kick Key** (F), **Grenade Key** (G) |
| [Remove screen shake](#remove-screen-shake-and-recoil) | **ViewFeel > Shake Degrees** to 0 |
| [Remove recoil](#remove-screen-shake-and-recoil) | **ViewFeel > Max Kick** to 0 |
| Remove the walking bob | Untick **Player Controller > View Bob** on the Player prefab |
| [Remove the weapon's sway](#remove-the-weapons-sway-and-sprite-kick) | **Bob Amount** to 0 on each weapon |
| [Remove screen blood](#remove-screen-blood) | **ScreenBlood > Most Shown** to 0 |
| [Turn gore off by default](#turn-gore-off-by-default) | Variable `GoreLevel` to 0 |
| [Remove bullet holes, blood stains or scorch marks](#remove-bullet-holes-stains-and-scorches) | Their size on the **Fx** script to 0 |
| [Remove shell casings](#remove-shell-casings-and-muzzle-light) | Clear **Casing Prefab** on each weapon |
| [Remove the muzzle light](#remove-shell-casings-and-muzzle-light) | **Flash Light** to 0 on each weapon |
| Remove jumping | Untick **Player Controller > Can Jump** on the Player prefab |
| Walk unless the run key is held | Untick **Player Controller > Always Run** on the Player prefab |
| [Remove the crosshair](#remove-the-crosshair) | Untick the HUD's **Crosshair** entity |
| [Stop monsters fighting each other](#stop-monsters-fighting-each-other) | Untick **Monster AI > Infights** on each enemy |
| [Make dropped items fall without a hop](#make-dropped-items-fall-without-a-hop) | **Drop Toss Up** and **Drop Toss Up Random** to 0 on each enemy |
| Change what you start with | The **Pistol Start** dispatches, see [Inside the player](12-Inside-The-Player#pistol-start-24-dispatches) |
| Let cheats work in the exported game | Tick **Cheats > Cheats In Exported Game** on the Player prefab |
| Change how textures look up close and far away | See [Rendering Settings](Rendering-Settings) |

## Remove grenades

Grenades come from the **QuickActions** script, which also does the kick, so the script stays and one line in it
changes.

1. Open `Scripts/Player/QuickActions.lua`.
2. Near the bottom, find this line:

   ```lua
   if Input.GetKeyDown(grenadeKey) and throwWait <= 0 then
   ```

3. Put `false and` in front of the test, so it can never be true:

   ```lua
   if false and Input.GetKeyDown(grenadeKey) and throwWait <= 0 then
   ```

4. Save. Pressing G now does nothing.

Then tidy up what's left of them:

- **The HUD counter.** Open `UI Layouts/HUD.uilayout`, click **Grenade Icon**, **Grenades Digit 1** and
  **Grenades Digit 2** in the hierarchy, and untick each one's enabled box at the top of the inspector.
- **The pickups.** Delete any **Grenade** and **Grenade Box** pickups from your levels (they live in
  `Prefabs/Pickups/Ammo`). The Backpack still adds one grenade, which now does nothing, so you can leave it.
- **The starting grenades.** Optional: on the Player prefab, set the **Pistol Start** row for `Grenades` to 0.

To bring grenades back, remove the `false and` again and tick the HUD entities.

## Remove the kick

Same script, the line above the grenade one:

1. Open `Scripts/Player/QuickActions.lua`.
2. Find:

   ```lua
   if Input.GetKeyDown(kickKey) and kickWait <= 0 then
   ```

3. Change it to:

   ```lua
   if false and Input.GetKeyDown(kickKey) and kickWait <= 0 then
   ```

4. Save. Pressing F now does nothing.

Explosive Barrels can still be shot. They just can't be kicked into a crowd any more.

**To remove both the kick and grenades,** you can instead remove the **QuickActions** component from the Player
prefab (its **⋮** menu, then **Remove**), and hide the grenade HUD entities as above. Keep in mind that's harder
to undo later than the one-line change.

## Remove screen shake and recoil

**Where:** `Prefabs/Player/Player.prefab`, the **ViewFeel** script.

Every shake in the kit goes through ViewFeel: shots, explosions and the kick. So one field turns them all off.

| To remove | Set |
|---|---|
| All screen shake | **Shake Degrees** to 0 |
| All recoil (the view jumping up when you fire) | **Max Kick** to 0 |

**To keep shake, but less of it,** lower **Shake Degrees**, or lower **Max Shake** so shakes can't pile up.

**To remove it from one weapon only,** leave ViewFeel alone and open that weapon in
`Prefabs/Weapons/In Hand`. On its **Weapon** script, set **Shake** and **Recoil** to 0.

**To remove it from explosions only,** set **Shake Strength** to 0 on the **Explosion** script of each prefab in
`Prefabs/Effects` whose name ends in *Explosion*.

## Remove the weapon's sway and sprite kick

**Where:** each prefab in `Prefabs/Weapons/In Hand`, the **Weapon** script. Each weapon has its own numbers, so
change every weapon.

| To remove | Set |
|---|---|
| The weapon swinging while you walk | **Bob Amount** to 0 |
| The picture jumping down with each shot | **Sprite Kick** to 0 |

## Remove screen blood

**Where:** `UI Layouts/HUD.uilayout`, the **Screen Blood Control** entity, the **ScreenBlood** script.

Set **Most Shown** to 0. Blood never shows on the screen, however hard you're hit.

Players can also turn it off themselves: screen blood follows the Gore option in the Options menu, and Off has none.

## Turn gore off by default

The Options menu's **Gore** row (Off, Normal, Extra) sets the variable `GoreLevel`. It starts at 1, Normal.

To start new players at Off, open **Project Settings > Global Event Variables** and set `GoreLevel` to 0. Players
who have already picked a Gore setting keep theirs, because the menu saves it.

Off means no blood, no screen blood, no blood stains and no monsters bursting into pieces. Monsters still die and
leave bodies.

## Remove bullet holes, stains and scorches

**Where:** `Prefabs/Player/Player.prefab`, the **Fx** script.

| To remove | Set |
|---|---|
| Bullet holes on walls, floors and ceilings | **Hole Size** to 0 |
| The stain a burst monster leaves | **Gib Stain Size** to 0 |
| The pool of blood under a body | **Pool Stain Size** to 0 |
| Explosions' burn marks | **Scorch Size** to 0 |

To keep them but have fewer on screen at once, lower **Max Stains** in **World Settings > Rendering** (see
[Rendering Settings](Rendering-Settings)). The oldest ones are removed first.

## Remove shell casings and muzzle light

**Where:** each prefab in `Prefabs/Weapons/In Hand`, the **Weapon** script.

| To remove | Do |
|---|---|
| Shell casings flying out | Clear **Casing Prefab** |
| The room lighting up with each shot | Set **Flash Light** to 0 |

## Remove the crosshair

Open `UI Layouts/HUD.uilayout`, click **Crosshair** in the hierarchy and untick its enabled box at the top of the
inspector.

## Stop monsters fighting each other

When one monster hurts another by accident, the hurt one turns on it, as in Doom. To stop that, open each prefab in
`Prefabs/Enemies` and untick **Monster AI > Infights**. See [Monster AI](Monster-AI).

## Make dropped items fall without a hop

A Zombie's clip hops up when it dies, as in source ports such as ZDoom. For the original Doom's drop straight to the
floor, open each prefab in `Prefabs/Enemies` and, on its **DoomMonster** script, set **Drop Toss Up**,
**Drop Toss Up Random** and **Drop Toss Sideways** to 0.

Next: back to the [guide's contents](Beginners-Guide)
