## 5.0.0 Early January
   * API changes
      * all rotations are in degrees.  i.e. shape.rotate() is in degrees, not radians.  The shape.rotateDeg() has been deprecated
      * new overloaded getters and setters.  i.e. setDraggable(true) -> draggable(true) and getDraggable() --> draggable().  The verbose getter and setters are still available, but developers are encouraged to use the overloaded functions.
      * Line, Spline, Polygon, and Blob have been combined into Line.  A spline is a line with tension.  A polygon is a line with closed=true.  A blob is a line with tension and closed=true.
      * Sprite animations keys are now an array of numbers, not an array of object literals with x, y, width and height keys.  This drastically cuts down the verbosity of Sprite instantiation
      * Sprite index attr changed to frameIndex
      * all multi-dimensional inputs and outputs must be object literals for performance reasons.  i.e. shape.setScale(1) will no longer work.  You need to use shape.setScale({x: 1, y: 1}); 
      * before* events have been deprecated due to performance reasons.  They were causing a performance overhead that isn't really necessary.
      * the listening attribute can now be set to true, false, or "inherit".  The default is "inherit".  Explicitly setting a node's listening attribute to false will now disable listening, and not behave as an inherit.
      * the visible attribute can now be set to true, false, or "inherit".  The default is "inherit".  Explicitly setting a node's visible attribute to false will now force the element to be hidden, and not behave as an inherit.
      * every method that does not return something now returns this
      * new layer hitGraphEnabled flag allows you to explicitly enable or disable the hit graph in order to improve drawing performance when it's not needed
      * new node transformsEnabled attr allows you to explicitly enable or disable transforms for a particular node to greatly improve drawing performance.  This is useful if you want your app to perform as fast as possible, and you don't plan on rotating or scaling your shapes, or using nested transforms.  The transformsEnabled attr can be set to "all", "none", or "position"
      * filters are now set with the filters() method.  The setFilter() method has been deprecated
      * All filter APIs have changed.  Please see the documentation for new methods.
      * Node getLevel() method changed to getDepth()
      * drawFunc() changed to sceneFunc() and drawHitFunc() changed to hitFunc() for consistency.  the draw() method internally uses the sceneFunc function to render the scene graph and the hitFunc function to render the hit graph.  the drawScene() method only uses the sceneFunc function and the drawHit() method only uses the hitFunc function.
      * the Image createImageHitRegion method has been replaced with the Shape drawHitFromCache() method which works for all shapes, not just images.  In addition to giving us the ability to create more accurate hit regions for images with transparent pixels, it also allows us to create hit regions for filtered shapes.
      * the color component API has changed a lot.  fillR() has changed to fillRed(), fillB() has changed to fillBlue(), etc.  The same goes for stroke and shadowColor components.  The RGB() methods have been removed because they have muddied up the API.  i.e. fillRGB(), strokeRGB(), and shadowColorRGB() have been removed.  The components are now actual attrs.  the fill attr has priority over components.  i.e. if you set fill to 'blue' but you set the fillRed and fillGreen values, the fill will resolve to blue.
      * changed dashArray attr to dash
   * New Features
      * New filters.  KineticJS now supports Blur, Brighten, Emboss, Enhance, Grayscale, HSV, Invert, Kaleidoscope, Mask, Noise, Pixelate, Posterize, RGB, Sepia, Solarize, and Threshold
      * New Arc shape.  Thanks [binoculars](https://github.com/binoculars)!
      * New Ring shape.  Thanks [binoculars](https://github.com/binoculars)!
      * You can now create hit regions for filtered shapes using drawHitFromCache()
   * Enhancements
      * new caching mechanism.  Rather than using toImage() to create an image, and then instantiating a Kinetic.Image shape, you can how just use shape.cache().  You can also use shape.clearCache() to clear the cache.
      * now anything can be filtered, not just images.  This includes shapes, groups, and even entire layers
      * multiple filters can now be applied, in any order
      * Sprite afterFrame() method has been deprecated.  You can achieve the same functionality, with more flexibility, by listening for the index attr change.  i.e. sprite.on('indexChange', function(){...});
      * Star numPoints attr is defaulted to 5
   * Bug Fixes
      * shape edge anti-aliased pixel event detection now works correctly.  Thanks [fogbrain99](https://github.com/fogbrain99) for getting this started!
      * stage.setDraggable(false) now correctly disables drag and drop for the stage.  Thanks [Dieter](https://github.com/Moeriki)!
      * clipping now correctly clips the hit graph

## Eventually
  * Pending
      * consider creating new fill priority, 'rgb' and 'hsv' to handle rgb and hsv components
      * provide config option to only apply shadows to the fill, and to apply opacity to both fill and stroke without the buffer canvas, for perf reasons.
      * investigate making toImage() synchronous like filters.  Also look into stage.toDataURL
      * iOS image squash bug https://github.com/ericdrowell/KineticJS/pull/654#issuecomment-27648187
      * 3rd party plugins links.  crosshair: https://github.com/ericdrowell/KineticJS/pull/723
      * support rgba with util color getter
      * multiple tween perf issue https://github.com/ericdrowell/KineticJS/issues/539
      * cornerRadius should work for Line, and all shapes.  When shapes have cornerRadius defined, it should use the Line algorithm.  Shapes dependent on this would be Rect, Wedge, Line (Spline), Polygon (Blob) close this pull request when done: https://github.com/ericdrowell/KineticJS/pull/158
      * investigate out of sync tween behavior of clown lab
      * replace tension with interpolation
      * see if it's possible to force subscribe on events to improve performance
      * unit test for https://github.com/ericdrowell/KineticJS/pull/676
      * new distortion transform based on https://github.com/ericdrowell/KineticJS/pull/514
      * unit test for filter applied to image with set width and height https://github.com/ericdrowell/KineticJS/commit/0c38e3cf391e80195af29bc2b75e3e967748c62b
      * node.js support https://github.com/ericdrowell/KineticJS/pulls?direction=asc&page=1&sort=created&state=open
      * create unit test for toJSON change https://github.com/ericdrowell/KineticJS/pull/661
      * clipping regions + shadows causes JS error https://github.com/ericdrowell/KineticJS/issues/620#issuecomment-25640920
      * if line points are undefined, you get a js error
      * remove animation._handleAnimation.  make sure only one RAF is active at a time.
      * create web worker system for expensive operations (i.e. pixel manipulations
      * move opacity and shadow logic from shape level to container level.  Otherwise, when applying opacity or shadows to a container level, the result is not correct
      * need to support id arrays for clone use case.
      * Animations should hook into clip region.  https://github.com/hugo-agbonon/KineticJS/commit/28856e7ba739cb5058466b1169e72d6f54926764
      * when dragging and dropping, render the hit graph, but do not fire mouse events.  This enables people to write custom collision detection algos.  Also, it is currently not possible to detect mouse events on shapes that are animating 
      * drag and drop layer issues.  high priority https://github.com/ericdrowell/KineticJS/issues/404#issuecomment-23283575
      * text defaults are pretty terrible.  Should default to black color, etc.
      * multi touch causes js error https://github.com/ericdrowell/KineticJS/issues/449
      * jsdom support (easy change) https://github.com/ericdrowell/KineticJS/pull/190
      * add() should work like moveTo() if the node has already been added to stage  https://github.com/ericdrowell/KineticJS/issues/426 https://github.com/ericdrowell/KineticJS/issues/434
      * if cropping an image, auto set width and height if width and height aren't set.  Otherwise, the image width and height is defaulted to the original image width and height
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
      * stage.clone() doesn't work correctly https://github.com/ericdrowell/KineticJS/issues/707
      * ability to access a node's tweens.  Maybe even support tween selectors.
      * create special animation mechanism when the layer only contains sprites https://github.com/ericdrowell/KineticJS/issues/700
      * get rid of getters setters.  Just overload a single method
      * Kinetic.Text() with no config throws exception
      * investigate 8 pixel fallback for anti-aliasing problem https://github.com/ericdrowell/KineticJS/issues/382#issuecomment-21283814
      * anti-aliased pixels break event model when nodes are nested https://github.com/ericdrowell/KineticJS/issues/455, https://github.com/ericdrowell/KineticJS/issues/433 investigate anti-alias pixel detection.  It's an issue for some people: https://github.com/ericdrowell/KineticJS/issues/382
      * consider enabling an array of nodes for a tween.  It would be interesting to be able to tween the same properties of multiple nodes with a single tween.
      * need to rework opacity mechanism.  if you have two shapes layered on top of eachother inside of a layer, and you set the layer opacity to 0.5, you'll be able to see the bottom shape below the top shape, because 0.5 was applied to each shape individually.  This is incorrect.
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