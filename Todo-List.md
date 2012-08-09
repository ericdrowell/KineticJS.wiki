Here's my todo list of things that I plan on eventually supporting, in no particular order.  The items consist of ideas that I've had over time, bug reports, and enhancement requests.

* investigate pixel color hash hit detection threshold with custom context rendering (proposed by Ben from Platfora)
* setTouchPos may not be working on mobile when page is scrolled 
* transitioning radius property doesn't work
* increasing dragThrottle should actually slow the drag and drop down.  I have it backwards
* each Animation frame object should keep track of the time, timeDiff, and lastTime properties
* pixel detection fails in FF http://www.kineticjs.com/forum/viewtopic.php?f=8&t=998&p=3176#p3176 
* JS error when using setDraggable(false) http://www.kineticjs.com/forum/viewtopic.php?f=8&t=994&p=3175#p3175
* are hidden shapes trapping mouse events?
* when using image fill, event detection performance is really bad.  Need to investigate path context customization
* Create module on the home page that lets you configure a custom build to reduce file size. 
* once you set an image fill, you can't change it to a gradient fill http://www.kineticjs.com/forum/viewtopic.php?f=8&t=921
* move dragAnim property from the stage to Kinetic.Global
* investigate isObject, because it apparently isn't working as expected http://www.kineticjs.com/forum/viewtopic.php?f=8&t=769&p=3156#p3156
* problem with crop and scaling http://www.kineticjs.com/forum/viewtopic.php?f=8&t=991&p=3155#p3155
* group.toImage() may not be working correctly http://www.kineticjs.com/forum/viewtopic.php?f=8&t=981&p=3151#p3151
* coerce Number to String if dev defines text property as a number and not a string
* possible problem when selecting groups from stage or layer using .get()
* startDrag method to initiate drag and drop without mousing down first.  would also need stopDrag		
* skew transform					
* need to look into possibly finding another way to handle animation restarts, people are having issues because things get confusing when there's multiple stages.  maybe each stage needs to keep track of its own animation time		
* line caps for Path			
* consider adding drag and drop draw logic to animation engine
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
* text shadow only applies to first line of multi-line text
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