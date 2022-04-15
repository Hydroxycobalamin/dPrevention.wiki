#TODO: Explain how to install dPrevention, explain commands and how dPrevention works.

# Features

* Players can claim their areas themselves. They need 'blocks' a dPrevention related currency. 'blocks' are also obtainable via play time.
* Players can expand and shrink their areas via dPrevention tool. To obtain it they must use the /dPrevention tool command.
* Players can add and remove flags to their claims(they must have the proper permission to do that) and also let specific user bypass them.
* Players can see info about their blocks and current claims via `/dPrevention info`.
* Players can obtain a maximum of 2000 blocks per time and 25 blocks every 5 minutes. It's configurable in the config.

* Admins can create admin claims via `/dPrevention [cuboid/ellipsoid/polygon] [<name>]`
* Created admin claims can be managed via `/dprevention admininfo`.
* Admins can access Player claims by using the `/dprevention info <name>`.
* Admins bypassing flags when they have a permission in the format: `dPrevention.bypass.<flag>`
* A claim reaches from 0 to the maximum height limit by default. The default depth can be changed in the config, useful for 1.18 servers.
* Areas do have a priority. Useful for admin claims. It's not available for players yet.
* Vehicles are protected aslong the vehicle-hijacking config option is set to false.

# Permissions
|Permission|Description|Type
|---|---|---|
|denizen.clickable|Any user should have this permission. It allows players to click on clickables from denizen. https://meta.denizenscript.com/Docs/Commands/clickable|Player
|dPrevention.command.flags|Allows players to access the /flags command to change flags of his claim.|Player|
|dPrevention.command.main|Allows players to access the /dPrevention command, to access claim info and get the claim tool.|Player|
|dPrevention.command.blockshop|Allows players to access the /blockshop command.|Player|
|dPrevention.flag.\<flag\>|Allows players to change a specific flag on their own claims. Use * as catch all.|Player|
|dPrevention.bypass.\<flag\>|Allows admins or moderators to bypass flags. Replace \<flag\> with a * to bypass all or use the flag name.|Admin|
|dPrevention.admin|Allows admins to alter world flags and create admin claims.|Admin|

# Flags
|Flag|Description|Type
|---|---|---|
|block-break|Prevents players from breaking blocks.|Player|
|block-place|Prevents players from placing blocks and hanging entities.|Player|
|use|Prevents players from using doors, levers, buttons, pressure_plates, and anvils|Player|
|lighter|Prevents players from using flint_and_steel and fire_charges|Player|
|pvp|Prevents PvP|Player|
|container-access|Prevents players from accessing containers.|Player|
|teleport-item|Prevents players from teleporting into the claim.|Player|
|item-frame-rotation|Prevents players from rotating item_frames.|Player|
|vehicle-ride|Prevents players from accessing vehicles. Get bypassed by the users ride-whitelist.|Player|
|fire-damage|Prevents blocks from burning.|Block|
|block-fades|Prevents blocks from fading.|Block|
|block-grows|Prevents blocks from growing.|Block|
|block-ignites|Prevents blocks from igniting.|Block|
|tnt|Prevents blocks from exploding. Prevents also explosions from entities.|Block/Entity|
|vehicle-break|Prevents the breaking of vehicles|Vehicle|
|vehicle-place|Prevents Dispensers and Players from placing vehicles.|Player/Block|
|block-change|Prevents entities from changing blocks|Entity|
|entity-damage|Prevents damage by entities|Entity|
|piston|Prevents pistons from modifying claims|Block|
|lava-spread|Prevents lava from spreading.|Block|
|water-spread|Prevents water from spreading.|Block|
|~spawn-monster~|~Prevents monsters from spawning.~ Deprecated: Use entities flag with `monster` matcher. |~Entity~|
|~spawn-living~|~Prevents living-entities from spawning.~ Deprecated: Use entities flag with `monster` matcher. |~Entity~|
|entities|Prevents specific entities from spawning.|Entity|

# Create and expand claims.

Use the `/dprevention tool` command to get your tool. Right Click with the tool in your hand to either change the mode to `claim` or `expand`, depending if you're outside or inside a claim.

## Claim Mode

Left click a block with your tool to start your selection and mark your first corner. Afterwards right click a block to mark the last corner and create your claim. Areas will expand from 0 to the maximum height of the world by default.

## Expand Mode

Left click a corner of your claim, highlighted as `glowstone` to mark the first location. Right click a block to mark the last corner and either expand or shrink your claim.

# Configure Flags

There are two ways to configure flags. Either you run the /flags command in the area or you use /dprevention info to configure flags from far away.

## Flag-Menu Controls

### Leftclick

A simple left click will toggle the flag to true or false. If it's a flag that requires additional input such as the `entities` flag it will ask you to provide this input via chat. To remove additional input, you can simply type it again so for example if the input was ZOMBIE and you want to allow ZOMBIEs to spawn on your claim, simply type ZOMBIE again.

### Shift + Leftclick

Via Shift + Leftclick you can whitelist specific players to bypass your flags. The flag MUST be `false` to make it work. To remove a whitelisted player simply type his name again.

### Shift + Rightclick

Shift + Rightclick will output all players you whitelisted for the flag you clicked on.

### dPrevention command

If you use /dprevention info, a menu will appear. In this menu you can left click a claim to access the flag menu. Via right click you can delete your claims, you will be prompted to type `delete`. The Grass_Block below will show your 'blocks'. If you have more than 45 Claims, you can change the page by clicking on the `stone` in the bottom right corner via left and right click.

# FAQ

## Create a claim as player
To create a claim you must right-click outside a claim with the `dPrevention tool` in your hand. You will automatically be set to the claim-mode. Now you have to mark the two points which mark the size of your claim. The first one with a left click and the second one with a right click. The order is important. Leftclicking will reset the selection. Once you have defined the second corner, the claim will be created automatically.

## Resizing the claim
To expand or shrink your claim you must right-click inside your claim with the `dPrevention tool` in your hand. You will automatically be set to the expand-mode. You have to left-click a corner of your claim, which are highlighted as glowstones. Once you have done this, you only need to right-click on the second point. The claim will automatically shrink or expand depending which block you rightclicked.

## Adding and Removing players to/from the claim
To allow other people for example to build on your claim, you have to whitelist them onto your claim. Todo that you have to open the Flag-menu of your claim via `/flags` while you standing inside your claim or access the menu via the `/dprevention info` menu. 

You would have to whitelist them on `block-break`, `block-place` and `use` if you want to allow him to open doors and such.

You can add a player whitelist a player by Shift + Rightclick on the specific flag and writing the players name in the chat when asked for. The flag should be set to Denied, otherwise any player can bypass the flag.

If a player is provided which is already whitelisted it will remove him from the whitelist.
 