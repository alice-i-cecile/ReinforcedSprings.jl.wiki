Three modes: play, build and learn. Toggle between them using static-location icons that fade based on what's active.

# Play mode

## Play area
Scrolling, resizable interactive vector canvas.

## Information panel
- hotkeys and interaction behavior
- FPS
- toggle mode

## Interaction
- click to follow mouse
- click to pick up contraption by a point. Shift and control click selects multiple nodes to hold by.
- apply force with arrow keys
- apply torque with z/x
- custom hotkeys for custom behaviour

# Build mode

## Construction area
Same graphical presentation as play area, but time is frozen and interaction modes are different.

## Information panel

### Settings tab
- properties of contraption as a whole
- properties of selected point(s) and dependent springs
- environmental settings

Change parameters using this interface.

Nothing selected -> environment settings
Point selected -> exact settings for point
Two points selected -> exact settings for spring connecting them
Multiple points selected -> summary statistics for points and springs, aggregate settings changes by rescaling

### Premades tab
- create points
- add springs

## Interaction
- node selection with left click, control and shift
- lasso style multiselect
- add node by clicking in empty space
- add connection by right clicking when more than one node selected
- reset + save as starting position
- Ctrl + A to select all nodes

# Learn mode
Set a goal and hyperparameters. Observe optimization process with tensorboard-style tracking and displaying exemplars in a grid.

