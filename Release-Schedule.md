## 4.7.0 Mid September
   * API Changes
      * Split the Canvas class into Canvas and Context.  Canvas is now a complete wrapper around the HTML5 canvas element, and Context is a complete wrapper around the HTML5 canvas context.  Shape draw functons are now passed a Kinetic.Context which is used for all rendering.
      * canvas.fill(shape) changed to context.fillShape(shape)
      * canvas.stroke(shape) changed to context.strokeShape(shape)
      * canvas.fillStroke(shape) changed to context.fillStrokeShape(shape)
      * when creating custom shapes, it's no longer necessary to use canvas.getContext().  The Kinetic.Context object is passed directly into the draw function.
   * New Features
      * if you set the Kinetic.enableTrace flag to true, you'll have access to a new context trace, which records every context method execution and property setter.  This is very useful if you plan on writing unit tests for custom shapes.  You can access the trace string with context.getTrace(), or you can access the trace array directly via context.traceArr
      * you can now override the device pixel ratio by setting Kinetic.pixelRatio to a numeric value, such as 1 or 2
   * Bug Fixes
      * mouseout event now fires before mousemove (Thanks [Elliot](https://github.com/ElliotChong)!)
      * Applying filters to PNG images with semi-transparent pixels multiple times no longer dilutes the transparent pixels.  Thanks [Andrew](https://github.com/ippo615)!
      * calling getAbsolutePosition() no longer affects the node's relative position.  This was a regression bug introduced in v4.6.0
      * clipping regions now work correctly when the device pixel ratio != 1.  Thanks for the help [Mark](https://github.com/Riball)!
      * pixel ratio adjustments now work correctly in Firefox
      * fixed wrong condition to detect whether look for a new path segment if an arc is used within the path.  Thanks [therth](https://github.com/therth)!
   * Pending
      * improve text.getHeight() docs https://github.com/ericdrowell/KineticJS/issues/586#issuecomment-23384259
      * remove clipFunc from container config docs.  add clip, clipx, clipy, etc.
      * add return info to every method that returns something (docs)
      * add enableStrokeScale docs to shape config, and other related attrs

## 4.7.1 Early November
  * Pending
      * cornerRadius should work for Line, and all shapes.  When shapes have cornerRadius defined, it should use the Line algorithm.  This algo could be a Shape method (otherwise every shape would depend on Line)
      * when dragging and dropping, render the hit graph, but do not fire mouse events.  This enables people to write custom collision detection algos.  Also, it is currently not possible to detect mouse events on shapes that are animating 
      * drag and drop layer issues.  high priority https://github.com/ericdrowell/KineticJS/issues/404#issuecomment-23283575
      * Kinetic.Text() with no config throws exception
      * shadow logic needs to be redone.  shapes with fill and stroke don't get shadows applied correctly.  I'm using a double rendering logic which isn't performant, and causes jagged edges.  If shadows are being used, we need to convert the shape into an image, draw it, and apply a shadow.  This will require synchronous toImage
      * investigate making toImage() synchronous like filters.  Also look into stage.toDataURL
      * text defaults are pretty terrible.  Should default to black color, etc.
      * multi touch causes js error https://github.com/ericdrowell/KineticJS/issues/449
      * jsdom support (easy change) https://github.com/ericdrowell/KineticJS/pull/190
      * add() should work like moveTo() if the node has already been added to stage  https://github.com/ericdrowell/KineticJS/issues/426 https://github.com/ericdrowell/KineticJS/issues/434
      * remove animation._handleAnimation.  make sure only one RAF is active at a time.
      * if cropping an image, auto set width and height if width and height aren't set.  Otherwise, the iamge width and height is defaulted to the original image width and height
      * Animations should hook into clip region.  https://github.com/hugo-agbonon/KineticJS/commit/28856e7ba739cb5058466b1169e72d6f54926764
      * need a public node.setTransform() method, and possibly also a node.setAbsoluteTransform() method https://github.com/ericdrowell/KineticJS/pull/566
      * mouse events don't work with strokeScaleEnabled https://github.com/ericdrowell/KineticJS/issues/530
      * enable multiple names per node https://github.com/ericdrowell/KineticJS/issues/375
      * an array for ids or not? https://github.com/ericdrowell/KineticJS/issues/375
      * drag and drop + moveTo https://github.com/ericdrowell/KineticJS/issues/122
      * applying filters to a resized image has the wrong result https://github.com/ericdrowell/KineticJS/pull/157
      * toDataURL generates black background for jpg mimetype (this was fixed before).  Moved the manual tests to unit tests.  Will need to update these tests as well
      * moveTo() needs to reassign animation nodes
      * circle radius of zero still renders https://github.com/ericdrowell/KineticJS/issues/372
      * destroy() needs to also remove event handlers etc.

## Eventually
   * Pending
      * investigate 8 pixel fallback for anti-aliasing problem https://github.com/ericdrowell/KineticJS/issues/382#issuecomment-21283814
      * anti-aliased pixels break event model when nodes are nested https://github.com/ericdrowell/KineticJS/issues/455, https://github.com/ericdrowell/KineticJS/issues/433 investigate anti-alias pixel detection.  It's an issue for some people: https://github.com/ericdrowell/KineticJS/issues/382
      * consider enabling an array of nodes for a tween.  It would be interesting to be able to tween the same properties of multiple nodes with a single tween.
      * need to rework opacity mechanism.  if you have two shapes layered on top of eachother inside of a layer, and you set the layer opacity to 0.5, you'll be able to see the bottom shape below the top shape, because 0.5 was applied to each shape individually.  This is incorrect.
      * investigation: is stage event delegation the best it can be?  it's not consistent with other nodes, but it does make it easy to bind events to the content element.  should it be stage.getContent().on() instead?
      * need a full build, core build, filters build, shapes build, and plugins build
      * ability to tween multiple nodes with a single tween to ensure that the nodes are tweened together
      * change filterRadius to blurRadius, and filterBrightness to brightness.
      * Brighten filter should auto round inputs.  The range should be -1 to 1
      * tween setAttr, removeAttr, setDuration, setEasing, etc.
      * tween color stops
      * fill pattern which is offset and has no-repeat option has distorted edges.   https://github.com/ericdrowell/KineticJS/issues/277#issuecomment-13536935
      * event object continues to bubble past the canvas when cancelBubble = true
      * animations keep running after changing tabs https://github.com/ericdrowell/KineticJS/issues/179
      * JS error when dragging from one stage into another stage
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
      * off() with no param should remove all listeners https://github.com/ericdrowell/KineticJS/issues/229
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