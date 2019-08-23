Three modes: build, play and learn. Toggle between them as tabs.

# Build mode

## Interface

### Properties
- properties of contraption as a whole
- properties of selected point(s) and dependent springs

Change parameters using this interface.

Nothing selected -> environment settings
Point selected -> exact settings for point
Two points selected -> exact settings for spring connecting them
Multiple points selected -> summary statistics for points and springs, aggregate settings changes by rescaling

### Premades
- create points
- add springs
- regular complete polygon graphs
- regular nearest neighbour polygon graphs
- add selection to premades

### Tools
- rotate
- mirror
- connect selected
- selection management

## Display
Same graphical presentation as play area, but time is frozen and interaction modes are different. Play state is not transferred, and reset every time something changes in Build.

### Interaction
- node selection with left click, control and shift
- lasso style multiselect
- add node by clicking in empty space
- add connection by right clicking when more than one node selected
- reset + save as starting position
- Ctrl + A to select all nodes
- standard cut, copy, paste
- Escape to clear selection

# Play mode

## Interface

### Settings
- engine selection
- accuracy vs. performance trade-off
- graphical settings

### Information
- hotkeys and interaction behaviour
- FPS

## Display
Interactive vector canvas.

### Interaction
- click to attempt to move towards mouse
- click to pick up contraption by a point. Shift and control click selects multiple nodes to hold by.
- apply force with arrow keys
- apply torque with z/x
- custom hotkeys for custom behaviour

# Learn mode
Set a goal and hyperparameters. Observe optimization process with tensorboard-style tracking and displaying exemplars in a grid.