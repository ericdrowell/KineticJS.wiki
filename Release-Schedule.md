## 4.5.5 Late July 2013
   * New Features
      * new addPoint() method for lines, splines, blobs, and polygons.  This enables you to quickly add a point to the points array without swapping out the entire array.
      * new Color Pack filters (thanks [ippo](https://github.com/ippo615)!)
      * new Convolute Pack filters (thanks [ippo](https://github.com/ippo615)!)
   * Enhancements
      * mouse and touch events can now be bound directly to the stage, i.e. mousedown, mouseup, click, dblclick, etc.  ex. stage.on('click', ...), when clicking on the an empty space on the stage, you will still get a click event fired, whose target node is the stage.
      * you can now use .get() with multiple selectors, such as layer.get('#myRect, .foo, Text');
      * further optimized batchDraw logic.  Each layer now has its own instance of a batch draw animation
      * you can now listen to tween reset events with the onReset config parameter.  This is handy for knowing when a tween has resetted after reversing it. (Thanks Keldon Jones!)
      * preventDefault() is no longer fired on mobile devices when the touch position is over an object that is not listening.  This is handy for cases when you want to be able to scroll the whole page by touch dragging pieces of the stage that aren't listening for events (Thanks Gabriel Florit for getting this started!)
      * getListening() and isListening() no longer takes ancestor listening state into account.  The listening state of a node should not be effected by its parents
   * Pending
      * need a full build, core build, filters build, shapes build, and plugins build
      * canvas elements need left and top set to zero
      * ability to tween multiple nodes with a single tween to ensure that the nodes are tweened together
      * need stage.batchDraw()
      * stage.draw() does not trigger draw event for individual layers
      * need ability to add event listeners to stage again, regardless if a shape is below the pointer
      * when changing spline or blob points, invalidate the all points cache, and then reset it in the draw function to improve performance
      * brighten filter tween causes opacity https://github.com/ericdrowell/KineticJS/issues/462#issuecomment-18667837
      * remove animation._handleAnimation.  make sure only one RAF is active at a time.
      * change filterRadius to blurRadius, and filterBrightness to brightness.
      * Brighten filter should auto round inputs.  The range should be -1 to 1
      * tween setAttr, removeAttr, setDuration, setEasing, etc.
      * tween color stops
      * investigate making toImage() synchronous like filters.  Also look into stage.toDataURL
      * tension points order bug https://github.com/ericdrowell/KineticJS/issues/291
      * if cropping an image, auto set width and height if width and height aren't set.  Otherwise, the iamge width and height is defaulted to the original image width and height
      * auto handle listening = true/false for performance https://github.com/ericdrowell/KineticJS/issues/483#issuecomment-18832158
      * take another look at on() and off().  it looks a bit messy
      * would be cool if the custom hit region could use Kinetic.Shapes so you don't have to simulate them.  
        example use case: draw a line that's 1 px thick, but draw a hit graph thats 5px thick 
      * anti-aliased pixels break event model when nodes are nested https://github.com/ericdrowell/KineticJS/issues/455, https://github.com/ericdrowell/KineticJS/issues/433 investigate anti-alias pixel detection.  It's an issue for some people: https://github.com/ericdrowell/KineticJS/issues/382
      * new Arrow plugin
      * need a getTextLines() method which returns the textArr property
      * new positionFunc method that works like dragFunc, except for positioning.
      * create special test suite for different custom build combos
      * initializer createAttrs() method is weird.  _init* is weird.  should all be _init();
      * clipX, clipY, clipWidth, and clipHeight attrs.  this would enable clipping transitions
      * clean up Path and TextPath code + docs
      * multi touch causes js error https://github.com/ericdrowell/KineticJS/issues/449
      * add() should work like moveTo() if the node has already been added to stage  https://github.com/ericdrowell/KineticJS/issues/426 https://github.com/ericdrowell/KineticJS/issues/434
      * add logic which enforces that Layers can only be added to Stage, and Shapes and Groups can only added to Layers or Groups
      * jsdom support (easy change) https://github.com/ericdrowell/KineticJS/pull/190
      * pixel ratio seems to be causing problems on mobile when setting stage width and height http://stackoverflow.com/questions/15682589/kineticjs-on-mobile-setting-2-different-width-and-sizes pixel ratio also seems to break on Samsung galaxy Android device.  Scene is scaled incorrectly.
      * pixel ratio + clipping function is broken: http://stackoverflow.com/questions/17077427/scaling-issue-with-custom-clipfunc-on-retina-kineticjs/17091875#17091875
      * click event should not happen after DD https://github.com/ericdrowell/KineticJS/issues/357
      * drag and drop doesn't work correctly when layer has an offset https://github.com/ericdrowell/KineticJS/issues/276
      * check opacity = 0 https://github.com/ericdrowell/KineticJS/issues/400
      * need a addSizeGetterSetter method which builds x, y, width, and height methods.  i.e. image crop
      * consider creating stage pannable property
      * tween onReset https://github.com/ericdrowell/KineticJS/pull/480
     
## 4.5.6 Sometime in September
   * Pending
      * multiple tweens on the same node seems broken in the manual tests.  see 'simple tween' test
      * investigate 8 pixel fallback for anti-aliasing problem https://github.com/ericdrowell/KineticJS/issues/382#issuecomment-21283814
      * mouse events don't work with strokeScaleEnabled https://github.com/ericdrowell/KineticJS/issues/530
      * consider changing Path to SVG.  A lot of people don't realize that it's an SVG importer
      * it appears that most browsers support drawImage(svg) which would perform much better than the Path shape.  look into this http://stackoverflow.com/questions/17581415/does-kineticjs-have-library-support-for-svg
      * possibly rethink sprite.  should it work more like tween?  play and reverse? seek? etc.
      * change offset property to center (back compat!)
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
      * nodejs support
      * new Glow filter
      * don't preventDefault for events that are not related to drag and drop https://github.com/ericdrowell/KineticJS/issues/162#issuecomment-11675103
      * circle radius of zero still renders https://github.com/ericdrowell/KineticJS/issues/372
      * make sure click and dblclick can work together http://www.html5canvastutorials.com/kineticjs/html5-canvas-path-mouseover/#comment-848392785 
      * Text gradients and patterns
      * applying filters to a resized image has the wrong result https://github.com/ericdrowell/KineticJS/pull/157
      * toDataURL generates black background for jpg mimetype (this was fixed before).  Moved the manual tests to unit tests.  Will need to update these tests as well
      * moveTo() needs to reassign animation nodes
      * take a second look at extend() https://github.com/ericdrowell/KineticJS/pull/497
      * text vertical align (have to get this in because a lot of people need it)
      * new Arc and Ring shape
      * string coordinates concatenate.  need to convert to number https://github.com/ericdrowell/KineticJS/issues/286
      * latest version of FF fails sometimes with image onload, may consider using try catch - https://github.com/ericdrowell/KineticJS/issues/285
      * right and middle click should not trigger drag and drop
      * make all appropriate methods chainable
      * destroy() needs to also remove event handlers etc.
      * off() with no param should remove all listeners
      * investigate Sprite image hit region using an image source with transparent pixels
      * investigate true collision detection.  Lots of people need this
      * accelerated canvas support / CocoonJS https://github.com/ericdrowell/KineticJS/issues/225

## Eventually
   * Pending
      * attrs could also be set to functions to improve flexibility https://github.com/ericdrowell/KineticJS/issues/533
      * investigate applying opacity at container and shape level, rather than just the shape level with abs opacity.  This will enable better grouping opacity support
      * stroke patterns and gradients just like fill.  Also need to update stroke tutorial with color stroke, pattern stroke, and dashed stroke 
      * text path drag and drop
      * fill pattern which is offset and has no-repeat option has distorted edges.   https://github.com/ericdrowell/KineticJS/issues/277#issuecomment-13536935
      * toDataURL() needs to handle case where no layer has been added https://github.com/ericdrowell/KineticJS/pull/159
      * investigate optimizations for mobile, such as an option to not generate hit canvases
      * create memory test page and make sure that node removal reduces memory footprint
      * enhance AMD support by wrapping entire Kinetic namespace in define()
      * animations keep running after changing tabs https://github.com/ericdrowell/KineticJS/issues/179
      * remove all cases of kineticjs specific listeners if possible.  otherwise I need to tweak the off() method such that kineticjs specific listeners aren't removed
      * JS error when dragging from one stage into another stage
      * getChildren should have some filtering smarts https://github.com/ericdrowell/KineticJS/issues/313
      * events, and drag and drop no longer works when container element is scaled with CSS3
      * new once() method
      * ability to blend shapes together, i.e. composites such as multiply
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