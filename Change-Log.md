## v4.0.1 Coming Soon
* Enhancements
   * Dependency on Class utility has been removed because it was really slowing down Node instantiations.  New custom solution is about 2x faster
   * Reintroduced full Circle shape, in which Kinetic.Circle no longer points to Kinetic.Ellipse.  There were too many issues arising from the mixed data type of radius, in which the Ellipse radius could be a number or an object with an x and y property.  Separating the two classes adds a small bit of code to the build file (the Circle class is small), in exchange for a much simpler and stable code base.
* Bug Fixes
   * layer moveToTop(), moveToBottom(), moveUp(), and moveDown() now correctly reorder the scene canvases
   * Sprite afterFrame function now only executes once because its purpose is for animation key switching.  Once the key has switched, it doesn't make sense to continue executing the afterFrame function because the sprite is now on a different animation.
   * getIntersections now returns the correct shapes that intersect a point
   * radius property is now transitionable
   * now removing color key from shapes hash when a shape is removed from stage
   * FF should no longer fail when using non integer coordinates with methods dependent on getImageData() because the pixel coordinates are now rounded
* Pending
   * event detection may not be working on mobile devices when zoomed in. 
   * in the function _getContentPosition, you are using document.documentElement.scrollTop and document.documentElement.scrollLeft to find out how many pixels the screen has been scrolled.
But it seems like document.documentElement.scrollTop is not supported by all browser.
On iPhone safari, the value is always 0, even if the screen has been scrolled vertically.
This is causing the event detection to stop working when the page has been scrolled.
Maybe use something like document.documentElement.scrollTop || document.body.scrollTop?
   * setTouchPos may not be working on mobile when page is scrolled 
   * the all transitions tutorial seems a little jumpy at the end, as if it's forcing a completion too soon
   * need to add drawBuffer() and drawScene() methods to stage.  This will require special drawChildren methods
   * JS error when using setDraggable(false) http://www.kineticjs.com/forum/viewtopic.php?f=8&t=994&p=3175#p3175
   * once you set an image fill, you can't change it to a gradient fill http://www.kineticjs.com/forum/viewtopic.php?f=8&t=921
   * text shadow only applies to first line of multi-line text

## v4.0.0 Aug 21 2012
* New Features
   * new drawBuffer() method which only redraws the buffer canvas
   * new drawScene() method which only redraws the scene
   * new getIntersection() method returns an object with shape and pixel data
   * new createBufferImage() method generates a special image to be drawn on the buffer which enables high precision event detections for images
   * new clearBufferImage() method clears the buffer image and return to the default buffer rectangle
* Enhancements
   * new hit detection algorithm with complexity of O(1), which means that hit detection performance is constant regardless of the number of shapes.  i.e. you can have tens or hundreds of thousands of nodes, and event detection will still be lightning fast.  **Thanks to Ben and the Platfora team for suggesting the color key hash technique!**
   * Kinetic.Animation is no longer tied to the stage.  You can now create as many animations as you like using new Kinetic.Animation()
   * drag and drop is now hooked into the animation engine to leverage dynamic frame rates.  This greatly improves performance on mobile devices 
   * There's no longer a distinction between path detection and pixel detection.  The event engine now uses one strategy
   * removed saveImageData() and clearImageData() methods
   * alpha property has changed to opacity
* Bug Fixes
   * Animation last time is now correctly calculated after stopping and restarting an animation
   * stage.toDataURL() now works correctly with jpg layers (thanks jfollas!)

## v3.10.5 Aug 2 2012
* New Features
   * new TextPath plugin lets you write text along arbitrary paths (Thanks jfollas!!  This was quite an undertaking)
* Enhancements
   * animations are now silky smooth
   * Improved drag and drop performance by introducing dragThrottle
   * improved drawing performance
   * removed layer draw throttling and event throttling because they weren't working very well with the dynamic animation 
   * transition callback is now executed immediately after node draw
frame rates, and were causing uncessary problems.  
* Bug Fixes
   * layer canvas context is now correctly removed from the dom when a layer is removed from the stage
   * text fill now works correctly when text shadow has been applied and no textbox fill has been applied
   * changing the font size now correctly updates the text data
   * stage.stop() no longer throws a JS error if an animation has been started and restarted several times

## v3.10.4 Jul 22 2012
* New Features
   * new toImage() method converts any node into an image for the purpose of caching which can greatly improve drawing performance (as much as 4x faster for simple shapes)
   * new applyFilter() method which enables you to apply filter logic to images (e.g. grayscale, inverting colors, etc.)
   * on attr change handler event object now contains oldVal and newVal property
* Enhancements
   * toDataURL can now be used synchronously with layers, groups, and shapes. Stage toDataURL() is still asynchronous
   * saveData() has changed to saveImageData(), and clearData() has changed to clearImageData()
   * saveImageData() and clearImageData() now work with any node, including the stage, layers, and groups
   * new on beforeAttrChange event handler which fires immediately before setting an attribute (in contrast to on attrChange, which fires immediately after an attr is updated)
   * custom shapes draw functions are now passed a context to draw onto.
* Bug Fixes
   * getTransform() now takes into account center offset which fixes a bug related to the getAbsoluteTransform method not working correctly when parent nodes had an offset (Thanks Vijai!)
   * the stage ids and names hashes are now updated correctly whenever a node's id or name changes (thanks Andreas Gerstmayr for getting this started!)
   * Image getWidth() and getHeight() now correctly return width and height regardless if the width and height were set or not during instantiation
   * getContentPosition now correctly takes into account CSS styling (Thanks Yannick!)


## v3.10.3 Jul 8 2012
* New Features
   * new inheritiance model which enables you to more easily extend or add custom methods to Kinetic classes
   * new Text newline support '\n'
   * new clone method which clones any Kinetic object, including the object's user defined event listeners (kicked off by matteo78)
* Enhancements
   * getIntersections can now be called from any Container, including Groups and Layers.
   * greatly improved Sprite animation performance by hooking into the global animation object
* Bug Fixes
   * RegularPolygon Shape now generates the correct getters and setters
   * Container remove() method now correctly removes children nodes
   * mouseout is no longer triggered when moving from one node to another node inside the same container
   * stage.on() now correctly binds events
   * getIntersections no longer returns invisible shapes
   * attr change events no longer bubble
   * afterFrame Sprite event handler now correctly fires on the defined index


## v3.10.2 Jul 1 2012
* New Features
   * Text automatic wordwrap is now supported based on width and height properties
   * new Text lineHeight property
   * Text boxes can now have rounded corners
   * Text width and height properties now define the text box width and height
   * new Text getBoxWidth() and getBoxHeight() return the text box dimensions
   * new clearBeforeDraw layer attribute which allows you to skip layer clearing on each draw
* Enhancements
   * Text align property now reffers to the text alignment inside of the text box. The verticalAlign property has been removed
   * Text shape detection type is now defaulted to path.
   * improved drawing performance
   * you can now unset any attribute with null, 0, or ''. Setting an attribute to undefined will have no effect
   * transition attr updates now trigger attr change events
* Bug Fixes
   * toJSON() no longer unsets attr functions and images (thanks Jonathan Griggs!)
   * attr change event now correctly fires for root attrs when setting child attr
   * Ellipse radius change no longer fires duplicate attr change event