#TODO: Explain how to install dPrevention, explain commands and how dPrevention works.

## Features

* Players can claim their areas themselves. They need 'blocks' an dPrevention related currency.
* Players can also expand or shrink their areas via dPrevention tool. To obtain it they must use the /dPrevention tool command.
* Players can add and remove flags to their claims and also let specific user bypass them.
* Players can see info about their blocks and current claims via /dPrevention info

* Admins can create admin claims via. /dPrevention cuboid/ellipsoid/polygon
* Admins bypassing flags when they have a permission in the format: dPrevention.bypass:<flag>
* A claim reaches from 0 to 255 by default. The default depth can be changed in the config, useful for 1.18 servers.
* Players can obtain a maximum of 2000 blocks per time and 25 blocks every 5 minutes. It's also configurable in the config.

## Permissions
|Permission|Description|Type
|---|---|---|
|denizen.clickable|Any user should have this permission. It allows players to click on clickables from denizen. https://meta.denizenscript.com/Docs/Commands/clickable|Player
|dPrevention.command.flags|Allows players to access the /flags command to change flags of his claim.|Player|
|dPrevention.command.main|Allows players to access the /dPrevention command, to access claim info and get the claim tool.|Player|
|dPrevention.flag.\<flag\>|Allows players to change a specific flag on their own claims. Use * as catch all.|Player|
|dPrevention.bypass.\<flag\>|Allows admins or moderators to bypass flags. Replace \<flag\> with a * to bypass all or use the flag name.|Admin|
|dPrevention.admin|Allows admins to alter world flags and create admin claims.|Admin|

## Create and expand claims.

Use the `/dprevention tool` command to get your tool. Right Click with the tool in your hand to either change the mode to `claim` or `expand`, depending if you're outside or inside a claim.

### Claim Mode

Left click a block with your tool to start your selection and mark your first corner. Afterwards right click a block to mark the last corner and create your claim. Areas will expand from 0 to 255 if the configuration is not changed.

### Expand Mode

Left click a corner of your claim, highlighted as `glowstone` to mark the first location. Right click a block to mark the last corner and either expand or shrink your claim.