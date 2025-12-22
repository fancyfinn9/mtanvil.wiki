# Introduction

**mtanvil** is a Python library for parsing and editing Luanti world files.

# Quickstart

### Installing
Installing mtanvil is as simple as running `pip install mtanvil` in your terminal.

### Loading a world
```py
import mtanvil as anvil

world = anvil.World.from_file('/path/to/map.sqlite')
```

### Loading a mapblock
```py
mapblock = world.get_mapblock((0,0,0))
```

### Example: Setting a node and writing to the world file
```py
import mtanvil as anvil

world = anvil.World.from_file('/path/to/map.sqlite')

mapblock = world.get_mapblock((0,0,0))

mapblock.set_node((0,1,0), "default:goldblock")

world.set_mapblock((0,0,0), mapblock.serialize())

world.close()
```