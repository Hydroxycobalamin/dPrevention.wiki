# TODO

Add documenation about used flags, what which flag returns and how to make use of dPrevention.

# Items
The 'blocks' currency can be obtained from any item which is flagged with `dPrevention.blocks:<ElementTag(Number)`. It will be taken when the player right clicks with this item in his hand.

# Flags
All flags dPrevention uses are under the dPrevention flag.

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
|dPrevention.remove_cuboid|\<CuboidTag\>|Returns the current CuboidTag which is marked for deletion.|

## World Flags
The following world flags are provided by dPrevention

|Flag|Object|
|---|---|
|dPrevention.areas.cuboids|\<ListTag(ElementTag)\>|
|dPrevention.areas.ellipsoids|\<ListTag(ElementTag)\>|
|dPrevention.areas.polygons|\<ListTag(ElementTag)\>|

#TODO
add more flags, also explain them