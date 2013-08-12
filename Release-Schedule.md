## 4.6.0 Late August
   * New Features
      * new clip attr, and the following new methods, setClip(), setClipX(), setClipY(), setClipWidth(), setClipHeight(), getClilp(), getClipX(), getClipY(), getClipWidth(), getClipHeight()
      * layer.clear() can now accept a clipping region.  Coupled with using the clearBeforeDraw: false flag, this enables you to manually clear areas of a layer before each redraw to fine tune performance.
   * Enhancements
      * Now using an internal caching system for all expensive operations.  This has **increased rendering performance by about 18%**
      * in an effort to improve performance, draw events no longer bubble.  Now only layers fire draw events.  For example, lets say you have 100 shapes, each inside of a group, and you redraw the layer.  This would fire 100 (shapes) + 100 (groups) + 1 (layer) + 1 (stage) = 202 draw events.  That's a lot of work for the browser.  Now, only one event will be fired at the layer level
      * new image cropping methods.  getCrop(), getCropX(), getCropY(), getCropWidth(), getCropHeight(), setCrop(), setCropX(), setCropY(), setCropWidth(), and setCropHeight()
      * getVisible returns the visible attr.  isVisible determines if the node is visible by taking ancestors into account
      * getListening returns the listening attr.  isListening determins if the node is listening by taking ancestors into account
      * deprecated the clipFunc attr in favor of clip, which has a rectangular perimeter
   * Pending
      * reinvestigate shadow application logic.  Do we really need to call _fill twice?  can we draw a solid transparent shape to create the shadow?
      * new filters by ippo615 https://github.com/ippo615
      * Kinetic.Text() with no config throws exception


## 4.6.1 Late September
  * Pending
      * investigate making toImage() synchronous like filters.  Also look into stage.toDataURL
      * getVisible should return visible attr, isVisible should return calculated value
      * text defaults are pretty terrible.  Should default to black color, etc.
      * brighten filter tween causes opacity https://github.com/ericdrowell/KineticJS/issues/462#issuecomment-18667837
      * remove animation._handleAnimation.  make sure only one RAF is active at a time.
      * if cropping an image, auto set width and height if width and height aren't set.  Otherwise, the iamge width and height is defaulted to the original image width and height
      * anti-aliased pixels break event model when nodes are nested https://github.com/ericdrowell/KineticJS/issues/455, https://github.com/ericdrowell/KineticJS/issues/433 investigate anti-alias pixel detection.  It's an issue for some people: https://github.com/ericdrowell/KineticJS/issues/382
      * multi touch causes js error https://github.com/ericdrowell/KineticJS/issues/449
      * add() should work like moveTo() if the node has already been added to stage  https://github.com/ericdrowell/KineticJS/issues/426 https://github.com/ericdrowell/KineticJS/issues/434
      * jsdom support (easy change) https://github.com/ericdrowell/KineticJS/pull/190
      * pixel ratio seems to be causing problems on mobile when setting stage width and height http://stackoverflow.com/questions/15682589/kineticjs-on-mobile-setting-2-different-width-and-sizes pixel ratio also seems to break on Samsung galaxy Android device.  Scene is scaled incorrectly.
      * pixel ratio + clipping function is broken: http://stackoverflow.com/questions/17077427/scaling-issue-with-custom-clipfunc-on-retina-kineticjs/17091875#17091875
      * investigate 8 pixel fallback for anti-aliasing problem https://github.com/ericdrowell/KineticJS/issues/382#issuecomment-21283814

## 4.6.2 Late October
  * Pending
      * mouse events don't work with strokeScaleEnabled https://github.com/ericdrowell/KineticJS/issues/530
      * enable multiple names per node https://github.com/ericdrowell/KineticJS/issues/375
      * store array for ids https://github.com/ericdrowell/KineticJS/issues/375
      * drag and drop + moveTo https://github.com/ericdrowell/KineticJS/issues/122
      * applying filters to a resized image has the wrong result https://github.com/ericdrowell/KineticJS/pull/157
      * toDataURL generates black background for jpg mimetype (this was fixed before).  Moved the manual tests to unit tests.  Will need to update these tests as well
      * moveTo() needs to reassign animation nodes
      * circle radius of zero still renders https://github.com/ericdrowell/KineticJS/issues/372
      * destroy() needs to also remove event handlers etc.
      * fill pattern which is offset and has no-repeat option has distorted edges.   https://github.com/ericdrowell/KineticJS/issues/277#issuecomment-13536935
      * event object continues to bubble past the canvas when cancelBubble = true
      * animations keep running after changing tabs https://github.com/ericdrowell/KineticJS/issues/179
      * JS error when dragging from one stage into another stage

## Eventually
   * Pending
      * investigation: is stage event delegation the best it can be?  it's not consistent with other nodes, but it does make it easy to bind events to the content element.  should it be stage.getContent().on() instead?
      * need a full build, core build, filters build, shapes build, and plugins build
      * ability to tween multiple nodes with a single tween to ensure that the nodes are tweened together
      * change filterRadius to blurRadius, and filterBrightness to brightness.
      * Brighten filter should auto round inputs.  The range should be -1 to 1
      * tween setAttr, removeAttr, setDuration, setEasing, etc.
      * tween color stops
      * auto handle listening = true/false for performance https://github.com/ericdrowell/KineticJS/issues/483#issuecomment-18832158
      * would be cool if the custom hit region could use Kinetic.Shapes so you don't have to simulate them.  
        example use case: draw a line that's 1 px thick, but draw a hit graph thats 5px thick 
      * new Arrow plugin
      * need a getTextLines() method which returns the textArr property
      * new positionFunc method that works like dragFunc, except for positioning.
      * create special test suite for different custom build combos
      * clean up Path and TextPath code + docs
      * consider creating stage pannable property
      * multiple tweens on the same node seems broken in the manual tests.  see 'simple tween' test
      * it appears that most browsers support drawImage(svg) which would perform much better than the Path shape.  look into this http://stackoverflow.com/questions/17581415/does-kineticjs-have-library-support-for-svg
      * possibly rethink sprite.  should it work more like tween?  play and reverse? seek? etc.
      * change offset property to center (back compat!)
      * getWidth() getHeight() for all shapes where possible
      * auto shape caching?  requires a getWidth() and getHeight() to crop the image
      * investigate custom fonts
      * rect rounded corners can accept an array.  images should also be able to use rounded corners
      * Label corner radius
      * Anchor plugin
      * nodejs support
      * new Glow filter
      * Text gradients and patterns
      * take a second look at extend() https://github.com/ericdrowell/KineticJS/pull/497
      * text vertical align (have to get this in because a lot of people need it)
      * new Arc and Ring shape
      * latest version of FF fails sometimes with image onload, may consider using try catch - https://github.com/ericdrowell/KineticJS/issues/285
      * right and middle click should not trigger drag and drop
      * make all appropriate methods chainable
      * off() with no param should remove all listeners
      * investigate Sprite image hit region using an image source with transparent pixels
      * investigate true collision detection.  Lots of people need this
      * accelerated canvas support / CocoonJS https://github.com/ericdrowell/KineticJS/issues/225
      * attrs could also be set to functions to improve flexibility https://github.com/ericdrowell/KineticJS/issues/533
      * investigate applying opacity at container and shape level, rather than just the shape level with abs opacity.  This will enable better grouping opacity support
      * stroke patterns and gradients just like fill.  Also need to update stroke tutorial with color stroke, pattern stroke, and dashed stroke 
      * text path drag and drop
      * toDataURL() needs to handle case where no layer has been added https://github.com/ericdrowell/KineticJS/pull/159
      * create memory test page and make sure that node removal reduces memory footprint
      * enhance AMD support by wrapping entire Kinetic namespace in define()
      * getChildren should have some filtering smarts https://github.com/ericdrowell/KineticJS/issues/313
      * events, and drag and drop no longer works when container element is scaled with CSS3
      * new once() method
      * ability to blend shapes together, i.e. composites such as multiply
      * mousewheel click and scroll support   
      * investigate adding stage management methods to the Kinetic namespace											
      * cloak and uncloak methods to hide and show shapes while still listening.  or have a listening type, cloak, ghost, or normal
      * .add([node1, node2, node3, node4])
      * give ability to apply opacity to stroke and fill separately.
      * MSGesture and MSPointer events for IE10
      * true multi touch
      * full screen mode
      * touchHold event