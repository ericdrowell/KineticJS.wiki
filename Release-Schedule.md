## 4.4.1 Early Apr 2013
   * New Features
      * new Mask filter (Thanks nicomlas!)
   * Bug Fixes
      * Sprite shapes now correctly take the default index value of 0 if the index is not defined
      * custom builds that have not included the DragAndDrop module now work correctly
      * Stage clear() now works correctly (Thanks alexahn!)
      * Last word of multi line text now correctly wraps, and text wrapping now correctly takes into account padding (Thanks Louis Jolibois!)
   * Pending
      * mobile panning no longer works https://github.com/ericdrowell/KineticJS/issues/335 (need functional test for this!!!)
      * pixel ratio seems to be causing problems on mobile when setting stage width and height http://stackoverflow.com/questions/15682589/kineticjs-on-mobile-setting-2-different-width-and-sizes pixel ratio also seems to break on Samsung galaxy Android device.  Scene is scaled incorrectly.
      * improve setDraggable and draggable config property documentation.  be clear about the difference between stage and non stage drag and drop
      * drawHit doesn't appear to clear the hit graph layer.  Also re-update this tutorial: http://www.html5canvastutorials.com/kineticjs/html5-canvas-pixel-detection-with-kineticjs/ I'm temporarily using draw instead of drawHit.  and this one... http://www.html5canvastutorials.com/kineticjs/html5-canvas-listen-or-dont-listen-to-events-with-kineticjs/.  related git ticket: https://github.com/ericdrowell/KineticJS/issues/353#issuecomment-15673563
      * points default breaks things because arrays are modified by reference https://github.com/ericdrowell/KineticJS/issues/363

## 4.4.2 Late Apr 2013
   * Pending
      * circle radius of zero still renders https://github.com/ericdrowell/KineticJS/issues/372
      * stage.destroy() doesn't work https://github.com/ericdrowell/KineticJS/issues/352
      * make sure click and dblclick can work together http://www.html5canvastutorials.com/kineticjs/html5-canvas-path-mouseover/#comment-848392785
      * click event should not happen after DD https://github.com/ericdrowell/KineticJS/issues/357
      * Text gradients and patterns
      * Anchor plugin
      * getAngleDeg in Wedge needs to use RotationGetter
      * JS error when destroying node while/after drag and drop https://github.com/ericdrowell/KineticJS/issues/296
      * tension points order bug https://github.com/ericdrowell/KineticJS/issues/291
      * layer context property, can be 2d, webgl, etc. https://github.com/ericdrowell/KineticJS/pull/282
      * filters should be able to take in a single, multiple values, or a config object
      * applying filters to a resized image has the wrong result https://github.com/ericdrowell/KineticJS/pull/157
      * drag and drop doesn't work correctly when layer has an offset https://github.com/ericdrowell/KineticJS/issues/276
      * toImage() returns full screen image on mobile devices (problem with pixel ratio)
      * toDataURL generates black background for jpg mimetype (this was fixed before).  Moved the manual tests to unit tests.  Will need to update these tests as well
      * moveTo() needs to reassign animation nodes
      * change setAttr to _setAttr.  new setAttr will call setter, which in turn uses _setAttr
      * investigate custom fonts
      * stage.hide() doesn't work.  already setup unit test
      * transitionTo config object should hook into special data type setters.  e.g. should be able to transition points attr with an array
      * text vertical align (have to get this in because a lot of people need it)

## 4.4.3 Late May 2013
   * Pending
      * public extend() method
      * improve documentation.  perhaps starting adding inline example code
      * new Arc and Ring shape
      * string coordinates concatenate.  need to convert to number https://github.com/ericdrowell/KineticJS/issues/286
      * latest version of FF fails sometimes with image onload, may consider using try catch - https://github.com/ericdrowell/KineticJS/issues/285
      * right and middle click should not trigger drag and drop
      * more chainable methods like on and off
      * destroy() needs to also remove event handlers, ids, names, etc.
      * off() with no param should remove all listeners
      * investigate Sprite image hit region using an image source with transparent pixels
      * Animation constructor should also allow an array of layers in case multiple layers need to be updated
      * shear transform, credit Daniel Kur
      * investigate true collision detection.  Lots of people need this
      * accelerated canvas support / CocoonJS https://github.com/ericdrowell/KineticJS/issues/225

## 4.4.4 Sometime in June 2013
   * Pending
      * investigate applying opacity at container and shape level, rather than just the shape level with abs opacity.  This will enable better grouping opacity support
      * investigate create getter and setter hash.  Create mappers to generate getter and setter method names that map to the key/value pairs in the hash.  This should improve instantiation performance a little bit.
      * new Glow filter
      * stroke patterns and gradients just like fill.  Also need to update stroke tutorial with color stroke, pattern stroke, and dashed stroke 
      * text path drag and drop
      * fill pattern which is offset and has no-repeat option has distorted edges.   https://github.com/ericdrowell/KineticJS/issues/277#issuecomment-13536935
      * toDataURL() needs to handle case where no layer has been added https://github.com/ericdrowell/KineticJS/pull/159
      * investigate optimizations for mobile, such as an option to not generate hit canvases
      * create memory test page and make sure that node removal reduces memory footprint
      * decouple drag and drop logic from Stage
      * include pixel ratio scale with transformation construction
      * new SpriteSheet Plugin
      * enhance AMD support by wrapping entire Kinetic namespace in define()
      * animations keep running after changing tabs https://github.com/ericdrowell/KineticJS/issues/179
      * remove all cases of kineticjs specific listeners if possible.  otherwise I need to tweak the off() method such that kineticjs specific listeners aren't removed
      * investigate pixel ratio performance
      * color transitions
      * nodejs support

## Eventually
   * Pending
      * JS error when dragging from one stage into another stage
      * getChildren should have some filtering smarts https://github.com/ericdrowell/KineticJS/issues/313
      * events, and drag and drop no longer works when container element is scaled with CSS3
      * new once() method
      * event object continues to bubble past the canvas when cancelBubble = true
      * rect rounded corners can accept an array.  images should also be able to use rounded corners
      * mousewheel click and scroll support   
      * investigate adding stage management methods to the Kinetic namespace
      * add() should work like moveTo() if the node has already been added to stage
      * Figure out a clean way to support groupings of nodes that can have other nodes in between them - may need to rethink z-index
      * name property should accept multiple names delimited by a space.  e.g. name: 'foo bar test' 
      * startDrag method to initiate drag and drop without mousing down first.  would also need stopDrag.  perhaps just call shape.fire('dragStart');												
      * cloak and uncloak methods to hide and show shapes while still listening.  or have a listening type, cloak, ghost, or normal
      * consider passing node to transition callback function, or be able to use this
      * enable simultaneous transitions.  For example, you might want to transition the position with a linear transition, and it's scale with an ease-in-out transition
      * have a way to cancel events before they happen, like canceling dragmove or dragend
      * .add([node1, node2, node3, node4])
      * give ability to apply opacity to stroke and fill separately.
      * loop transitions
      * rewind transitions
      * MSGesture and MSPointer events for IE10
      * if you transition a node, and then move the node into another layer, the transition object node needs to be updated
      * true multi touch
      * full screen mode
      * touchHold event