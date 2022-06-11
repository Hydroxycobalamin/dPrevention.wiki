# Currency
The 'blocks' currency can be obtained from any item which is flagged with `dPrevention.blocks:<ElementTag(Number)`. It will be taken when the player right clicks with this item in his hand.

# Flags
All flags dPrevention uses are under the `dPrevention` main key.

## Player Flags
The following player flags are provided by dPrevention

|Flag|Object|Description
|---|---|---|
|dPrevention.claim_mode|\<bool\>|If a player has this flag, he's in claim mode.|
|dPrevention.expand_mode|\<bool\>|If a player has this flag, he's in expand mode.|
|dPrevention.selection|\<CuboidTag\>|Holds the cuboid the player has selected while claiming/expanding|
|dPrevention.location|\<LocationTag\>|Holds the initial location, while expanding.|
|dPrevention.show_fake_locations|\<ListTag(LocationTag)\>|Returns the current locations of showfake, while expanding.|
|dPrevention.blocks.amount.in_use|\<ElementTag(Number)\>|Returns the amount of blocks, which are in use.|
|dPrevention.blocks.amount.per_time|\<ElementTag(Number)\>|Returns the amount of blocks, the player has received from playing.|
|dPrevention.blocks.amount.per_block|\<ElementTag(Number)\>|Returns the amount of blocks, the player has received from items.|
|dPrevention.blocks.reached_max|\<bool\>|Returns a boolean, which states whether the player has reached the blocks-per-time limit.|
|dPrevention.areas.count|\<ElementTag(Number)\>|Returns the number of areas the player owns.|
|dPrevention.areas.cuboids|\<ListTag(ElementTag)\>|Returns the cuboid note names that the player owns, in a list.|
|dPrevention.remove_area|\<AreaObject\>|Returns the current AreaObject which is marked for deletion.|
|dPrevention.type_integer|\<AreaObject\>|Returns the AreaObject which is marked for changing the priority.|
|dPrevention.inventory_menu|\<MapTag\>|Returns a map of pages(keys) and list of items(values), to fill the dPrevention_Menu.|
|dPrevention.allow.\<flag\>|\<bool\>|To reduce multifiring of events, the player receives a flag for a tick if he's allowed, to prevent it.|

## World Flags
The following world flags are provided by dPrevention

|Flag|Object|Description
|---|---|---|
|dPrevention.areas.cuboids|\<ListTag(ElementTag)\>|Returns all non-admin cuboid note names of the world.|
|dPrevention.areas.ellipsoids|\<ListTag(ElementTag)\>|Returns all non-admin ellipsoid note names of the world.|
|dPrevention.areas.polygons|\<ListTag(ElementTag)\>|Returns all non-admin polygon note names of the world.|
|dPrevention.areas.admin.cuboids|\<ListTag(ElementTag)\>|Returns all admin cuboid note names of the world.|
|dPrevention.areas.admin.ellipsoids|\<ListTag(ElementTag)\>|Returns all admin ellipsoid note names of the world.|
|dPrevention.areas.admin.polygons|\<ListTag(ElementTag)\>|Returns all admin polygon note names of the world.|

# Procedures
|Name|Input|Output|Description|
|---|---|---|---|
|dPrevention_get_costs|\<CuboidTag\>|\<ElementTag(Number)\>|Returns the costs of a cuboid|
|dPrevention_get_blocks|None|\<ElementTag(Number)\>|Returns the linked player's free blocks|
|dPrevention_get_areas|\<LocationTag\>|\<ListTag(AreaObject)\>|Returns a list of area objects on the location|
|dPrevention_info_data|\<MapTag\>|\<MapTag\>|Formats the claimed items in the dPrevention_menu. Shouldn't be touched|
|dPrevention_get_corners|\<CuboidTag\> \<LocationTag\>|\<ListTag(LocationTag)\>|Returns corners of a cuboid on a specific y level|
|dPrevention_generate_outline|\<CuboidTag\>|\<ListTag(LocationTag\>|Returns an outline optimized for debugblocks|
|dPrevention_create_corner|\<CuboidTag\> \<LocationTag\>|\<ListTag(LocationTag)\>|Returns fancy corners of a cuboid on a specific y level|
|dPrevention_check_flag|\<AreaObject\> \<flag\>|\<bool\>|Core usage only|


# Custom Events
## custom event id:dPrevention_area_created

Triggers: when a dPrevention area was created

Has Player: Always. - this adds switches 'flagged:\<flag name\>' + 'permission:\<node\>', in addition to the '\<player\>' link.

Contexts: 
|Context|Description|
|-------|-----------|
|<context.is_userclaim>|returns true if the claim is a userclaim.|
|<context.area>|returns the AreaTag of the dPrevention area.|

## custom event id:dPrevention_player_block_amount_changed

Triggers: when the block level of a player changes

Has Player: Always. - this adds switches 'flagged:\<flag name\>' + 'permission:\<node\>', in addition to the '\<player\>' link.

Contexts: 
|Context|Description|
|-------|-----------|
|<context.type>|returns flag type which was changed. Possible types are: `in_use`, `per_time`, `per_block`.|
|<context.amount>|returns blocks that were added or given.|
|<context.new_blocks>|returns the amount of free blocks the player has.|