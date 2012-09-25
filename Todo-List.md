Here's my todo list of things that I plan on eventually supporting, in no particular order.  The items consist of ideas that I've had over time, bug reports, and enhancement requests.

   * rect rounded corners can accept an array.  images should also be able to use rounded corners
   * mousewheel click and scroll support   
   * off() should not remove special kinetic listeners like mousedown.kinetic and widthChange.kinetic
   * investigate adding stage management methods to the Kinetic namespace
   * investigate custom request anim frame solution.  browser implementation is sometimes jumpy
   * the all transitions tutorial seems a little jumpy at the end, as if it's forcing a completion too soon
   * need to add drawBuffer() and drawScene() methods to stage.  This will require special drawChildren methods
   * JS error when using setDraggable(false) http://www.kineticjs.com/forum/viewtopic.php?f=8&t=994&p=3175#p3175
http://www.kineticjs.com/forum/viewtopic.php?f=8&t=921
   * sprite should have applyFilter and createImageBuffer methods that inherit from Image
   * stop animation race condition http://www.kineticjs.com/forum/viewtopic.php?f=8&t=773
   * line caps for Path
* setZIndex doesn't reorder layer canvas element. need to create a layer extender
* once the configurator is available, I should add an image loader utility class to help devs with loading images
* add() should work like moveTo() if the node has already been added to stage
* inner shadow vs outer shadow
* Figure out a clean way to support groupings of nodes that can have other nodes in between them - may need to rethink z-index
* create distinction between simulate() and fire().  fire() will fire a synthetic event, while simulate simulates a true event with bubbling.
* change evt.shape to evt.targetShape
* Investigate static Sprites using the Sprite class
* provide ability to set dragValidator which is a custom function that determines drag bounds and constraints
* toJSON and load() methods at Node level
* name property should accept multiple names delimited by a space.  e.g. name: 'foo bar test' 
* Create module on the home page that lets you configure a custom build to reduce file size. 
* move dragAnim property from the stage to Kinetic.Global
* investigate isObject, because it apparently isn't working as expected http://www.kineticjs.com/forum/viewtopic.php?f=8&t=769&p=3156#p3156
* problem with crop and scaling http://www.kineticjs.com/forum/viewtopic.php?f=8&t=991&p=3155#p3155
* group.toImage() may not be working correctly http://www.kineticjs.com/forum/viewtopic.php?f=8&t=981&p=3151#p3151
* coerce Number to String if dev defines text property as a number and not a string
* possible problem when selecting groups from stage or layer using .get()
* startDrag method to initiate drag and drop without mousing down first.  would also need stopDrag		
* skew transform										
* setSize and getSize could be moved to node level
* cloak and uncloak methods to hide and show shapes while still listening
* change simulate to fire
* transitionTo rotationDeg doesn't work
* set clipping area to layer for drawing performance with Layer property clip
* transitionTo should convert data types (i.e. radius, scale, etc)
* use getBlah() instead of attrs.blah internally in the code.  someone requested it because they overwrote a getter method which isn't getting applied internally.
* consider passing node to transition callback function
* reinvestigate dragBounds and dragConstraint logic.  stage and layer drag constraints don't work as expected.  need to revise
* reinvestigate remove() from Container class
* fill image rotation
* corner radius should accept a number or array [0, 0, 10, 10]
* enable simultaneous transitions.  For example, you might want to transition the position with a linear transition, and it's scale with an ease-in-out transition
* optimize json and don't add defaulted attrs to it
* optimize event handlers by setting them to outer functions, not inner functions (for performance reasons)
* have a way to cancel events before they happen, like canceling dragmove or dragend
* .add(node1, node2, node3, node4)
* make stroke an object and add type property which can be inner, outer, or center
* give ability to apply alpha to stroke and fill separately.
* loop transitions
* rewind transitions
* MSGesture and MSPointer events for IE10
* if you transition a node, and then move the node into another layer, the transition object node needs to be updated
* true multi touch
* (device pixel ratio) http://www.kineticjs.com/forum/viewtopic.php?f=4&t=510
* full screen mode?
* color transitions
* nodejs support
* investigate promise pattern for async operations