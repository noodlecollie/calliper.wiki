# Editing Operations
* Translate any object in local or global axes. Align to grid via origin, vertex, bounding box vertex, or other user-defined point.
* Rotate any object around local or global axes, or user-defined axis. Rotate around origin or other user-defined point.
* Scale any compatible object in local or global axes. Allow scaling from origin or from edge of bounding box, and along any combination of the chosen axes (ie. single axis, two axes or all three axes).
* Align operations to a grid. The grid can be aligned to world axes, or to the axes of a specific object.
* Change the grid's resolution, between 1 and 512 units, in powers of two.

# Camera Control
* Navigate the camera through mouse-look controls, toggleable on or off via a key. The speed and sensitivity of the controls should be configurable.
* Control the camera as in 3D modelling software, using orbit, track and dolly motions. The sensitivity of these controls should also be configurable (could use sensitivity from above).

# Brushes
* Create cuboid brushes via a bounding box, aligned to the grid. Clicking and dragging should resize the box in two dimensions; rolling the mouse wheel should change the depth in the third dimension.
* Create more complex brush primitives, eg. cylinders, toruses, arches.
* Update complex brush primitives live as their parameters are changed. Allow the user to modify a complex primitive's parameters for as long as possible, eg. until a clip operation converts a cylinder down to being a standard brush.

#Entities
* Create entities of a given type by clicking on the desired location in the 3D view.
* Create entities oriented to the normal of the surface that was clicked on.
* Continually create entities as the mouse is dragged across the view.
* Create entities scattered within a brush area, eg. within some radius around the point that was clicked on.
* Replicate entities along a given axis, eg. to create a stack of boxes.

# Compiling
* Configure the compile pipeline stages.
* Specify the input parameters to each stage, with the ability to choose from a number of variables that relate to the current map or project, eg. map file name.