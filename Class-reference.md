# `World`

# `MapBlock`

A `MapBlock` contains raw and parsed data from a MapBlock in a Luanti world (a 16x16x16 area).

## Attributes

* `data`
  * A dictionary of parsed MapBlock data (see [MapBlock dictionary]())

* `raw`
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