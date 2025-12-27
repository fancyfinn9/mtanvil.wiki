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

# Option 1: Get an existing node
node = mapblock.get_node((0,0,0))

# Option 2: Create a blank node
node = anvil.Node()
node.set_name("default:goldblock")

mapblock.set_node((0,0,0), node)

world.set_mapblock((0,0,0), mapblock)

world.close()
```