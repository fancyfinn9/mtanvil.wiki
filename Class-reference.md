In alphabetical order.

> Note: To avoid confusion, `monospace text` is used to denote a class

# `MapBlock`

Contains raw and parsed data from a MapBlock. A MapBlock is a 16x16x16 area in a Luanti world.

## Attributes

* `data` (dict)
  * A dictionary of parsed MapBlock data (see [MapBlock dictionary](MapBlock-dictionary))

* `raw` (bytes)
  * Raw binary data of the MapBlock from the world file
  * **Do not touch unless you know what you are doing**

## Methods

* `parse([data])`
  * Returns a MapBlock dictionary of the binary data provided
  * `data` defaults to `self.raw`

* `serialize([data, compressed])`
  * Returns the MapBlock dictionary in binary form
  * `data` defaults to `self.data`
  * If `compressed` is `True`, will compress the binary data with zstd according to [MapBlock format version 29](https://github.com/luanti-org/luanti/blob/master/doc/world_format.md#mapblock-serialization-format). Defaults to `True`

* `set_node(pos, param0, [param1, param2])`
  * Sets the node at `pos` to `param0`
  * Also sets the node's `param1` and `param2`. Both default to `0`
  * Handles node ID mapping automatically
  * Returns `self` (so you can chain the method)

# `Node`

Contains raw and parsed data from a node in a MapBlock.

## Attributes

* `data` (dict)
  * A dictionary of parsed node data (see [Node dictionary]())

* `raw` (dict)
  * Raw data of the node
  * **Do not touch unless you know what you are doing**

## Methods

* `set_name(name)`
  * Sets the node's name, eg `default:goldblock`

* `set_param1(param1)`
  * Sets the node's param1

* `set_param2(param2)`
  * Sets the node's param2

# `StaticObject`

Contains raw and parsed data from a static object in a MapBlock. Static objects are persistent freely moving objects in the world.

## Attributes

* `object_type` (int)
  * This can be one of two values:
  * `1`: Test object (in which case `data` will be `None`)
  * `7`: LuaEntity

* `pos` (tuple)
  * The world position at which the object is
  * Tuple format: `(pos_x, pos_y, pos_z)`

* `data` (dict)
  * A dictionary of parsed StaticObject data (see [StaticObject dictionary]())
  * If `object_type` is `1`, this will be `None`

* `raw` (bytes)
  * Raw binary data of the StaticObject from the world file
  * **Do not touch unless you know what you are doing**

## Methods

* `parse([data])`
  * Returns a StaticObject dictionary of the binary data provided
  * Returns `None` if the data provided is empty
  * `data` defaults to `self.raw`

* `serialize([data])`
  * Returns the StaticObject dictionary in binary form
  * Returns `None` is the data provided is empty
  * `data` defaults to `self.data`

# `World`

Contains a connection to the world file which provides it with the latest data.

## Methods

* `from_file(filepath)`
  * Creates a new `World` instance from the world file
  * **This is the primary way to construct a `World`**

* `list_mapblocks()`
  * Returns a list of all the MapBlocks present in the world file

* `get_mapblock(pos)`
  * Returns the specified `MapBlock`
  * If the MapBlock does not exist, returns `None`

* `get_all_mapblocks()`
  * Returns a list of tuples with all the MapBlocks present in the world file
  * Tuple format: `(pos_x, pos_y, pos_z, MapBlock)`

* `set_mapblock(pos, data)`
  * Writes the MapBlock data to the specified position in the world file
  * `data` should be serialized and compressed binary data
  * **You should ensure that the world is currently not in use by Luanti before writing to it**

* `close()`
  * Closes the database connection
  * **It is recommended that you run this once you're finished with the `World`**
