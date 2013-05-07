## 4.5.0 Early May 2013
   * API changes
      * The KineticJS Transition class has been deprecated in favor of the GreenSock Transitions (GSAP).  Please see the updated transition tutorials for the new API.  
      * Filters no longer require a callback.  They are now synchronous.  
      * Filters now access parameters via getters, such as getFilterBrightness().  This was done to enable filter transitions
   * New features
      * New Skew transform (thanks Daniel Kur and Dave Whipps!)
      * You can now manipulate individual color components of fill, stroke, and shadowColor, i.e. setFillRGB(), setFillR(), setFillG(), and setFillB(), along with corresponding getter methods.  This also makes it possible to transition colors, and individual color components
      * new image.clearFilter() method which clears the currently applied filter and returns the image back to its original state
      * new batchDraw() method which batches redraws together.  Calling batchDraw() multiple times on the same node in between animation frames results in only one redraw per animation frame.
      * new stage getLayers() method which maps to getChildren()
   * Enhancements 
      * Increased rendering performance by about 17% by adding matrix transform caching
      * animations can now be tied to a single layer, or an array of layers
      * All point attrs now have individual component getters and setters. i.e. in addition to setScale() and getScale(), you can now also use setScaleX(), setScaleY(), getScaleX(), and getScaleY()
      * You can now run multiple independent transitions on a single node
   * Bug Fixes
      * point getters and setters, such as getScale(), and getOffset(), now return unique default attrs and aren't affected by other node defaults.
   * Pending
      * fill in missing docs for getter setters
      * fix doc propertie https://github.com/ericdrowell/KineticJS/blob/master/src/plugins/Label.js#L107

## 4.5.1 Early June 2013
   * Pending
      * need to handle the case where user adds a node to multiple container.  perhaps run remove() automatically if it already has a parent.  https://github.com/ericdrowell/KineticJS/issues/426 https://github.com/ericdrowell/KineticJS/issues/434
      * use for var n=0, n++ in container clone https://github.com/ericdrowell/KineticJS/blob/master/src/Container.js#L164
      * label offsets don't work
      * script error when setting visible=false in layer constructor https://github.com/ericdrowell/KineticJS/issues/414
      * add logic which enforces that Layers can only be added to Stage, and Shapes and Groups can only added to Layers or Groups
      * jsdom support (easy change) https://github.com/ericdrowell/KineticJS/pull/190
      * toJSON and load doesn't work with Label.  Need a way to instantiate custom nodes.  Perhaps every class needs a className attribute. https://github.com/ericdrowell/KineticJS/issues/406
      * stage instantiation should clear container DOM
      * getChildren() should return a KineticJS collection so you can use each().  e.g. animation stress test lab
      * removeAll() doesn't work when children have children https://github.com/ericdrowell/KineticJS/issues/395
      * need a destroyAll()
      * pixel ratio seems to be causing problems on mobile when setting stage width and height http://stackoverflow.com/questions/15682589/kineticjs-on-mobile-setting-2-different-width-and-sizes pixel ratio also seems to break on Samsung galaxy Android device.  Scene is scaled incorrectly.
      * stage.hide() doesn't work.  already setup unit test
      * stage.destroy() doesn't work https://github.com/ericdrowell/KineticJS/issues/352
      * getAngleDeg in Wedge needs to use RotationGetter
      * tension points order bug https://github.com/ericdrowell/KineticJS/issues/291
      * click event should not happen after DD https://github.com/ericdrowell/KineticJS/issues/357
      * drag and drop doesn't work correctly when layer has an offset https://github.com/ericdrowell/KineticJS/issues/276
      * transitionTo config object should hook into special data type setters.  e.g. should be able to transition points attr with an array
      * check opacity = 0 https://github.com/ericdrowell/KineticJS/issues/400
      * need a addSizeGetterSetter method which builds x, y, width, and height methods.  i.e. image crop
      * investigate custom fonts
      * enable multiple names per node https://github.com/ericdrowell/KineticJS/issues/375
      * store array for ids https://github.com/ericdrowell/KineticJS/issues/375
      * change setAttr to _setAttr.  new setAttr will call setter, which in turn uses _setAttr

## 4.5.2 Sometime in August
   * Pending
      * investigate animation engine performance
      * investigate pixel ratio performance
      * reinvestigate draw performance.  How can we make it even faster?  Maybe we shouldn't use the _applyAncestorTransform for each draw, but instead keep track of the transform stack as the draw propagates through the children
      * rect rounded corners can accept an array.  images should also be able to use rounded corners
      * Label corner radius
      * Anchor plugin
      * new SpriteSheet Plugin
      * nodejs support
      * new Glow filter
      * don't preventDefault for events that are not related to drag and drop https://github.com/ericdrowell/KineticJS/issues/162#issuecomment-11675103
      * circle radius of zero still renders https://github.com/ericdrowell/KineticJS/issues/372
      * make sure click and dblclick can work together http://www.html5canvastutorials.com/kineticjs/html5-canvas-path-mouseover/#comment-848392785 
      * Text gradients and patterns
      * applying filters to a resized image has the wrong result https://github.com/ericdrowell/KineticJS/pull/157
      * toDataURL generates black background for jpg mimetype (this was fixed before).  Moved the manual tests to unit tests.  Will need to update these tests as well
      * moveTo() needs to reassign animation nodes
      * text vertical align (have to get this in because a lot of people need it)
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

## Eventually
   * Pending
      * investigate anti-alias pixel detection.  It's an issue for some people: https://github.com/ericdrowell/KineticJS/issues/382
      * investigate applying opacity at container and shape level, rather than just the shape level with abs opacity.  This will enable better grouping opacity support
      * investigate create getter and setter hash.  Create mappers to generate getter and setter method names that map to the key/value pairs in the hash.  This should improve instantiation performance a little bit.
      
      * stroke patterns and gradients just like fill.  Also need to update stroke tutorial with color stroke, pattern stroke, and dashed stroke 
      * text path drag and drop
      * fill pattern which is offset and has no-repeat option has distorted edges.   https://github.com/ericdrowell/KineticJS/issues/277#issuecomment-13536935
      * toDataURL() needs to handle case where no layer has been added https://github.com/ericdrowell/KineticJS/pull/159
      * investigate optimizations for mobile, such as an option to not generate hit canvases
      * create memory test page and make sure that node removal reduces memory footprint
      * decouple drag and drop logic from Stage
      * enhance AMD support by wrapping entire Kinetic namespace in define()
      * animations keep running after changing tabs https://github.com/ericdrowell/KineticJS/issues/179
      * remove all cases of kineticjs specific listeners if possible.  otherwise I need to tweak the off() method such that kineticjs specific listeners aren't removed
      * JS error when dragging from one stage into another stage
      * getChildren should have some filtering smarts https://github.com/ericdrowell/KineticJS/issues/313
      * events, and drag and drop no longer works when container element is scaled with CSS3
      * new once() method
      * event object continues to bubble past the canvas when cancelBubble = true
      * mousewheel click and scroll support   
      * investigate adding stage management methods to the Kinetic namespace
      * add() should work like moveTo() if the node has already been added to stage
      * Figure out a clean way to support groupings of nodes that can have other nodes in between them - may need to rethink z-index
      * name property should accept multiple names delimited by a space.  e.g. name: 'foo bar test' 												
      * cloak and uncloak methods to hide and show shapes while still listening.  or have a listening type, cloak, ghost, or normal
      * consider passing node to transition callback function, or be able to use this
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