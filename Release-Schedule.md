## 4.4.0 Late Mar 2013
   * New features
      * container clipping regions which can be applied to layers and groups.  Everything drawn on a container with a clipping region fits inside the region.  Clipping regions can also be transformed since they are tied to the container transform
      * new Label plugin which can be used to create text with backgrounds, simple tooltips, or pointer tooltips.
      * new Blur filter.  (Thanks Pavel Akhmetchanov!) 
      * new Text wrap attribute which can be set to none, word, or char (Thanks Louis Jolibois!)
      * new strokeScaleEnabled property which enables you to configure whether or not a stroke style scales as a shape scales, or as its ancestors scale  
      * new getAttr() method which enables you to get an attr by a dynamic key, rather then using the static getter method.  i.e. getX() vs. getAttr('x');
      * new getNodeType() method which returns the node type, such as "Stage", "Layer", "Group", or "Shape".
      * new startDrag() and stopDrag() methods to programmatically start and stop drag and drop
      * new getShapeType() method which returns the shape type if the node is a shape, such as "Rect", "Circle", "Text", etc.
   * Enhancements
      * improved overall Node instantiation time by about 66%, which means that your KineticJS apps will start up much faster
      * improved transition performance
      * serialized objects (JSON) are now about 3x more compact
      * when using event delegation, the target event property changed from "shape" to "targetNode" for consistency because now any node type can fire events.  i.e. var shape = evt.targetNode
      * now any node can use the draw() method, not just the stage and layers.  If draw() is used with groups and shapes, the layer is cleared, and just that node is drawn.
      * removed stage.reset() to avoid confusion.  If you'd like to start over with a new stage, just use stage.destroy() and then new Kinetic.Stage() again. 
      * all canvas elements now have predefined padding, margin, border, and background style overrides.
      * Path, TextPath, RegularPolygon, and Star shapes are now classified as plugins.  They will still exist in the Kinetic namespace.
      * TextPath fontSize is now in pixels like Text
      * Improved Text rendering performance (Thanks Louis Jolibois!)
      * removed simulate() method.  added new paramter to fire() which enables you to control whether or not the event bubbles
      * setUserPosition() and getUserPosition() changed to setPointerPosition() and getPointerPosition()
      * dynamic drag and drop layer functionality has been removed.  The performance benefit (very small) did not outweight the complexity that was being introduced into the code base to support it.  Too many edge cases.  High performance drag and drop can still be achieved by intelligently structuring your layers. 
      * removed Collection apply() method to avoid confusion.  For now, just use each()
   * Bug fixes
      * Fixed Text wrapping issues (Thanks Louis Jolibois!)
      * firing event which has no binding no longer throws an exception 
      * drag and drop on mobile no longer flickers (dynamic drag layer was removed)
      * beforeEvent event names are now correctly constructed
      * id selectors now work correctly during drag and drop
      * drag events now correctly bubble
      * dragend events now fire after mouseup/touchend events
      * transition callbacks are now executed after all sub-tweens have completed
      * mousedown on one shape, and mouseup on another shape, now correctly does not fire a click event on the second shape
      * removed beforeDraw and afterDraw methods.  you can now listen for draw events via .on('draw') or .on('beforeDraw').  Draw events now bubble.

## 4.4.1 Late Apr 2013
   * Pending
      * create getter and setter hash.  Create mappers to generate getter and setter method names that map to the key/value pairs in the hash.  This should improve instantiation performance a little bit.
      * new Glow filter
      * public extend() method
      * animation second param should only take a layer, an array of layers, or nothing.  It should not accept the stage as a parameter.
      * JS error when destroying node while/after drag and drop https://github.com/ericdrowell/KineticJS/issues/296
      * tension points order bug https://github.com/ericdrowell/KineticJS/issues/291
      * layer context property, can be 2d, webgl, etc. https://github.com/ericdrowell/KineticJS/pull/282
      * filters should be able to take in a single, multiple values, or a config object
      * applying filters to a resized image has the wrong result https://github.com/ericdrowell/KineticJS/pull/157
      * drag and drop doesn't work correctly when layer has an offset https://github.com/ericdrowell/KineticJS/issues/276
      * toImage() returns full screen image on mobile devices (problem with pixel ratio)
      * toDataURL generates black background for jpg mimetype (this was fixed before).  Moved the manual tests to unit tests.  Will need to update these tests as well
      * investigate applying opacity at container and shape level, rather than just the shape level with abs opacity.  This will enable better grouping opacity support
      * stroke patterns and gradients just like fill.  Also need to update stroke tutorial with color stroke, pattern stroke, and dashed stroke 
      * moveTo() needs to reassign animation nodes
      * JS error when dragging from one stage into another stage
      * improve documentation.  perhaps starting adding inline example code
      * new Arc and Ring shape
      * string coordinates concatenate.  need to convert to number https://github.com/ericdrowell/KineticJS/issues/286
      * latest version of FF fails sometimes with image onload, may consider using try catch - https://github.com/ericdrowell/KineticJS/issues/285
      * right and middle click should not trigger drag and drop
      * more chainable methods like on and off
      * destroy() needs to also remove event handlers, ids, names, etc.
      * off() with no param should remove all listeners
      * change setAttr to _setAttr.  new setAttr will call setter, which in turn uses _setAttr
      * investigate custom fonts
      * stage.hide() doesn't work.  already setup unit test
      * id hash value should be an array, not a single value. This has several benefits, and fixes dynamic drag layer issue with layer ids.
      * text path drag and drop
      * transitionTo config object should hook into special data type setters.  e.g. should be able to transition points attr with an array
      * investigate Sprite image hit region using an image source with transparent pixels
      * text vertical align (have to get this in because a lot of people need it)

## 4.4.2 Sometime in June 2013
   * Pending
      * Animation constructor should also allow an array of layers in case multiple layers need to be updated
      * fill pattern which is offset and has no-repeat option has distorted edges.   https://github.com/ericdrowell/KineticJS/issues/277#issuecomment-13536935
      * toDataURL() needs to handle case where no layer has been added https://github.com/ericdrowell/KineticJS/pull/159
      * investigate optimizations for mobile, such as an option to not generate hit canvases
      * shear transform, credit Daniel Kur
      * investigate true collision detection.  Lots of people need this
      * option to disable text wrap
      * asyncDraw attr which enables developers to declare if all drawings should hook into the async drawing engine or not
      * Anchor plugin
      * create memory test page and make sure that node removal reduces memory footprint
      * decouple drag and drop logic from Stage
      * include pixel ratio scale with transformation construction
      * auto shape caching with autoCache attr
      * new SpriteSheet Plugin
      * enhance AMD support by wrapping entire Kinetic namespace in define()
      * animations keep running after changing tabs https://github.com/ericdrowell/KineticJS/issues/179
      * remove all cases of kineticjs specific listeners if possible.  otherwise I need to tweak the off() method such that kineticjs specific listeners aren't removed
      * investigate pixel ratio performance
      * color transitions
      * nodejs support

## Eventually
   * Pending
      * getChildren should have some filtering smarts https://github.com/ericdrowell/KineticJS/issues/313
      * events, and drag and drop no longer works when container element is scaled with CSS3
      * new once() method
      * accelerated canvas support / CocoonJS https://github.com/ericdrowell/KineticJS/issues/225
      * keep size in proportion attr, e.g. keepProportions
      * create special setters for attrs containing type conversions like point, size, and rotation attrs
      * Text vertical align
      * investigate using the module pattern with cached methods to improve instantiation performance
      * event object continues to bubble past the canvas when cancelBubble = true
      * rect rounded corners can accept an array.  images should also be able to use rounded corners
      * mousewheel click and scroll support   
      * investigate adding stage management methods to the Kinetic namespace
      * add() should work like moveTo() if the node has already been added to stage
      * Figure out a clean way to support groupings of nodes that can have other nodes in between them - may need to rethink z-index
      * investigate TextPath extending Text
      * name property should accept multiple names delimited by a space.  e.g. name: 'foo bar test' 
      * startDrag method to initiate drag and drop without mousing down first.  would also need stopDrag.  perhaps just call shape.fire('dragStart');												
      * cloak and uncloak methods to hide and show shapes while still listening.  or have a listening type, cloak, ghost, or normal
      * transitionTo rotationDeg doesn't work
      * set clipping area to layer for drawing performance with Layer property clip
      * transitionTo should convert data types (i.e. radius, scale, etc)
      * use getBlah() instead of attrs.blah internally in the code.  someone requested it because they overwrote a getter method which isn't getting applied internally.
      * consider passing node to transition callback function, or be able to use this
      * enable simultaneous transitions.  For example, you might want to transition the position with a linear transition, and it's scale with an ease-in-out transition
      * optimize json and don't add defaulted attrs to it
      * have a way to cancel events before they happen, like canceling dragmove or dragend
      * .add(node1, node2, node3, node4)
      * give ability to apply opacity to stroke and fill separately.
      * loop transitions
      * rewind transitions
      * MSGesture and MSPointer events for IE10
      * if you transition a node, and then move the node into another layer, the transition object node needs to be updated
      * true multi touch
      * full screen mode
      * touchHold event
      * hook into transition animation object so that you can fire events after a certain period of time has passed