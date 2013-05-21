## 4.5.2 Late May 2013
   * API changes
      * Deprecated Ellipse shape.  Ellipses can be made by stretching a circle.  You can also maintain the stroke width using strokeScaleEnabled = false
      * changed getIntersections() method to getAllIntersections() to indicate that you may be getting more than you need.  This is a very slow method, and should only be used for special situations.  getIntersection() is a much better alternative
      * Label config API was rewritten.  You now need to instantiate individual Text and Tag shapes, and then add them to the Label group.  Please check the tutorials for examples.
      * LabelRect shape inside Label has changed to Tag.  i.e., the Label group is now made up of a Text shape and a Tag shape
      * nodeType and shapeType properties have been removed from toJSON output in favor of className.  when creating an element with Node.create, make sure that the json string contains a className property for each node
   * New features
      * add event is now fired when nodes are added.  event object with child property is passed.
      * new setAttr() method which can be used to set Kinetic attrs, or even custom attrs.  Custom attrs changes can also be subscribed to, just like Kinetic attrs.  i.e. shape.on('myAttrChange', ...);
      * new getType() to get node type.  Will return Stage, Layer, Group, or Shape
      * new getClassName() to get node class name.  Will return Stage, Layer, Group, and shape class names such as Rect, Circle, Text, etc.
   * Enhancements
      * getChildren() and getLayers() now return a Kinetic.Collection
   * Performance improvements
      * attr and draw changes no longer bubble.  This increases update/draw performance by about 25%
   * Bug fixes
      * stage tweens now work correctly
      * Label offsets now work correctly
      * Label serialization and deserialization now work correctly
      * When setting Layer visibility during instantiation, a JS error is no longer thrown
      * Tween onFinish now only fires once if you're tweening more than one property

## 4.5.3 Mid June 2013
   * Pending
      * really need to get jshint hooked into the build
      * initializer createAttrs() method is weird.  _init* is weird.  should all be _init();
      * multiple tween bug https://github.com/ericdrowell/KineticJS/issues/446
      * clipX, clipY, clipWidth, and clipHeight attrs.  this would enable clipping transitions
      * clean up Path and TextPath code + docs
      * multi touch causes js error https://github.com/ericdrowell/KineticJS/issues/449
      * tween kill() method
      * add() should work like moveTo() if the node has already been added to stage  https://github.com/ericdrowell/KineticJS/issues/426 https://github.com/ericdrowell/KineticJS/issues/434
      * add logic which enforces that Layers can only be added to Stage, and Shapes and Groups can only added to Layers or Groups
      * jsdom support (easy change) https://github.com/ericdrowell/KineticJS/pull/190
      * stage instantiation should clear container DOM
      * removeAll() doesn't work when children have children https://github.com/ericdrowell/KineticJS/issues/395
      * need a destroyAll()
      * pixel ratio seems to be causing problems on mobile when setting stage width and height http://stackoverflow.com/questions/15682589/kineticjs-on-mobile-setting-2-different-width-and-sizes pixel ratio also seems to break on Samsung galaxy Android device.  Scene is scaled incorrectly.
      * stage.hide() doesn't work.  already setup unit test
      * stage.destroy() doesn't work https://github.com/ericdrowell/KineticJS/issues/352
      * tension points order bug https://github.com/ericdrowell/KineticJS/issues/291
      * click event should not happen after DD https://github.com/ericdrowell/KineticJS/issues/357
      * drag and drop doesn't work correctly when layer has an offset https://github.com/ericdrowell/KineticJS/issues/276
      * check opacity = 0 https://github.com/ericdrowell/KineticJS/issues/400
      * need a addSizeGetterSetter method which builds x, y, width, and height methods.  i.e. image crop
     
## 4.5.4 Sometime in August
   * Pending
      * getWidth() getHeight() for all shapes where possible
      * enable multiple names per node https://github.com/ericdrowell/KineticJS/issues/375
      * auto shape caching?  requires a getWidth() and getHeight() to crop the image
      * rather than use toImage(), I would rather have a synchronous cache(); method.  When a shape attr change occurs, we can bust the cache automatically.
      * store array for ids https://github.com/ericdrowell/KineticJS/issues/375
      * investigate custom fonts
      * cache stage and layer for every node.  getStage() will return this.stage.  _getStage() will traverse the tree and determine the stage.  same for layer
      * drag and drop + moveTo https://github.com/ericdrowell/KineticJS/issues/122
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
      * new Arc and Ring shape
      * string coordinates concatenate.  need to convert to number https://github.com/ericdrowell/KineticJS/issues/286
      * latest version of FF fails sometimes with image onload, may consider using try catch - https://github.com/ericdrowell/KineticJS/issues/285
      * right and middle click should not trigger drag and drop
      * more chainable methods like on and off
      * destroy() needs to also remove event handlers, ids, names, etc.
      * off() with no param should remove all listeners
      * investigate Sprite image hit region using an image source with transparent pixels
      * investigate true collision detection.  Lots of people need this
      * accelerated canvas support / CocoonJS https://github.com/ericdrowell/KineticJS/issues/225

## Eventually
   * Pending
      * investigate anti-alias pixel detection.  It's an issue for some people: https://github.com/ericdrowell/KineticJS/issues/382
      * investigate applying opacity at container and shape level, rather than just the shape level with abs opacity.  This will enable better grouping opacity support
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
      * cloak and uncloak methods to hide and show shapes while still listening.  or have a listening type, cloak, ghost, or normal
      * have a way to cancel events before they happen, like canceling dragmove or dragend
      * .add([node1, node2, node3, node4])
      * give ability to apply opacity to stroke and fill separately.
      * MSGesture and MSPointer events for IE10
      * true multi touch
      * full screen mode
      * touchHold event