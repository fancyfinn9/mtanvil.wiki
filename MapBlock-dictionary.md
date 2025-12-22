Each `MapBlock` has a dictionary in `self.data` with the parsed data of the MapBlock.

The data is parsed from the raw binary data of the MapBlock. Please consult Luanti's [MapBlock Serialization Format](https://github.com/luanti-org/luanti/blob/master/doc/world_format.md#mapblock-serialization-format) for the binary data's documentation.

Some unnecessary values that exist in the raw binary data but are obsolete in this format (such as name lengths) or are dangerous to expose (such as fixed version numbers) have been removed.

***

## General values

* `was_compressed` (bool): Indicates whether the binary data was compressed with zstd or not.

* `version` (int): MapBlock format version number. Latest is 29.

* `flags` (dict): Flags for the MapBlock.
  * `is_underground` (bool): If true, Luanti will not calculate sunlight from above for this MapBlock.
  * `day_night_differs` (bool): Whether the lighting of the block is different on day and night.
  * `lighting_expired` (bool): Not used in format version 27 and above, see `lighting_complete` instead. If true, lighting is invalid and should be updated.
  * `generated` (bool): Whether the MapBlock has been generated yet. If false, the MapBlock is most likely filled with `CONTENT_IGNORE` and parts of structures (eg trees) from neighbouring MapBlocks.

* `lighting_complete` (dict): Indicates if the light is correct at the sides of a map block. If any is false, Luanti will automatically recompute light when both this block and its required neighbor are loaded. Nothing flags should always be set.
  * `nothing1` (bool)
  * `nothing2` (bool)
  * `nothing3` (bool)
  * `nothing4` (bool)
  * `night` (dict): Lighting at night
    * `X-` (bool)
    * `Y-` (bool)
    * `Z-` (bool)
    * `Z+` (bool)
    * `Y+` (bool)
    * `X+` (bool)
  * `day` (dict): Lighting during the day
    * Same as `night`

* `timestamp` (int): Timestamp when last saved, as seconds from starting the game. `4294967295` is an invalid/unknown timestamp, use when nothing should be done with the time difference.

## Name ID Mapping

* `name_id_mappings` (list): List of name ID mappings.
  * foreach mapping:
    * `id` (int): The ID in the node data that is used to represent this node.
    * `name` (string): The node name (eg "default:goldblock").



