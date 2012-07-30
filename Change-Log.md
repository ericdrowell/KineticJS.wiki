## Coming soon
* New Features
   * new TextPath plugin that lets you write text along arbitrary paths (Thanks jfollas!!  This was quite an undertaking)
* Enhancements
   * animations are now silky smooth
   * removed layer draw throttling and event throttling, as they weren't working very well with the dynamic animation frame rates, and were causing uncessary problems with a lot of developers.  
   * Improved drag and drop performance by introducing dragThrottle
   * Path, TextPath, Star, and Polygon are now plugins and can be downloaded separately from the core dist files
   * improved drawing performance
* Bug Fixes
   * layer canvas context is now correctly removed from the dom when a layer is removed from the stage
   * text fill now works correctly when text shadow has been applied and no textbox fill has been applied
* Pending
   * pixel detection fails in FF http://www.kineticjs.com/forum/viewtopic.php?f=8&t=998&p=3176#p3176 
   * JS error when using setDraggable(false) http://www.kineticjs.com/forum/viewtopic.php?f=8&t=994&p=3175#p3175
   * are hidden shapes trapping mouse events?
   * event handlers stick around after node has been removed http://www.kineticjs.com/forum/viewtopic.php?f=8&t=976
   * transition callback is called before node is drawn
   * when using image fill, event detection performance is really bad.  Need to investigate path context customization
   * when setting font size, box height is not reflected
   * stop() method may have a bug related to not correctly removing an animation id from the animations array.  take a look

## v3.10.4 Jul 22 2012 (Current)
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