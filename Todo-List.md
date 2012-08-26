Here's my todo list of things that I plan on eventually supporting, in no particular order.  The items consist of ideas that I've had over time, bug reports, and enhancement requests.

* event detection may not be working on mobile devices when zoomed in. 
* in the function _getContentPosition, you are using document.documentElement.scrollTop and document.documentElement.scrollLeft to find out how many pixels the screen has been scrolled.
But it seems like document.documentElement.scrollTop is not supported by all browser.
On iPhone safari, the value is always 0, even if the screen has been scrolled vertically.
This is causing the event detection to stop working when the page has been scrolled.
Maybe use something like document.documentElement.scrollTop || document.body.scrollTop?
* Node.moveTo() bypasses completely the Container.add() / Container.remove() methods, including the optional ._add() and ._remove() making it harder for a container to add logic for each node.
The set of methods on Node to change the z-index also access the Container.children array directly, hiding those changes from the container.
* Investigate static Sprites using the Sprite class
* getIntersections may not be working.  check unit tests
* layering Layers may not be working.  Write unit test for this case
* provide ability to set dragValidator which is a custom function that determines drag bounds and constraints
* be sure to round the position coordinates for imageData because it may fail in FF
* toJSON and load() methods at Node level
* the all transitions tutorial seems a little jumpy at the end, as if it's forcing a completion too soon
* sprite should have applyFilter and createImageBuffer methods that inherit from Image
* remove color key when shape is removed from stage
* punch action for sprite tutorial seems to speed up frame rate
* need to add drawBuffer() and drawScene() methods to stage.  This will require special drawChildren methods
* transitioning radius property doesn't work
* JS error when using setDraggable(false) http://www.kineticjs.com/forum/viewtopic.php?f=8&t=994&p=3175#p3175
* once you set an image fill, you can't change it to a gradient fill http://www.kineticjs.com/forum/viewtopic.php?f=8&t=921
* line caps for Path
* text shadow only applies to first line of multi-line text
* name property should accept multiple names delimited by a space.  e.g. name: 'foo bar test' 
* setTouchPos may not be working on mobile when page is scrolled 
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
* change alpha to opacity
* cloak and uncloak methods to hide and show shapes while still listening
* change simulate to fire
* transitionTo rotationDeg doesn't work
* off() should not remove special kinetic listeners like mousedown.kinetic and widthChange.kinetic
* don't try and detect events if _listening = false (private listening, not to be confused with public listening);
* set clipping area to layer for drawing performance with Layer property clip
* transitionTo should convert data types (i.e. radius, scale, etc)
* use getBlah() instead of attrs.blah internally in the code.  someone requested it because they overwrote a getter method which isn't getting applied internally.
* consider passing node to transition callback function
* reinvestigate dragBounds and dragConstraint logic.  stage and layer drag constraints don't work as expected.  need to revise
* reinvestigate remove() from Container class
* fill image rotation
* corner radius should accept a number or array [0, 0, 10, 10]
* stop animation race condition http://www.kineticjs.com/forum/viewtopic.php?f=8&t=773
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