Here's my todo list of things that I plan on eventually supporting, in no particular order.  The items consist of ideas that I've had over time, bug reports, and enhancement requests.

* accelerated canvas support https://github.com/ericdrowell/KineticJS/issues/225
* keep size in proportion attr, e.g. keepProportions
* Kinetic.Plugins.Tooltip
* new Arc shape
* create special setters for attrs containing type conversions like point, size, and rotation attrs
* Text vertical align
* investigate using classes to create rotation, position, scale, and offset properties, so that you can do stuff like shape.getFill().rotateDeg(45);
* investigate using the module pattern with cached methods to improve instantiation performance
* attach custom clipping function to a node via setClippingFunction() which clips portions of the node
* shear transform attr
* event object continues to bubble past the canvas when cancelBubble = true
* rect rounded corners can accept an array.  images should also be able to use rounded corners
* mousewheel click and scroll support   
* investigate adding stage management methods to the Kinetic namespace
* add() should work like moveTo() if the node has already been added to stage
* Figure out a clean way to support groupings of nodes that can have other nodes in between them - may need to rethink z-index
* investigate TextPath extending Text
* change evt.shape to evt.targetShape
* name property should accept multiple names delimited by a space.  e.g. name: 'foo bar test' 
* startDrag method to initiate drag and drop without mousing down first.  would also need stopDrag.  perhaps just call shape.fire('dragStart');		
* skew transform										
* cloak and uncloak methods to hide and show shapes while still listening.  or have a listening type, cloak, ghost, or normal
* transitionTo rotationDeg doesn't work
* set clipping area to layer for drawing performance with Layer property clip
* transitionTo should convert data types (i.e. radius, scale, etc)
* use getBlah() instead of attrs.blah internally in the code.  someone requested it because they overwrote a getter method which isn't getting applied internally.
* consider passing node to transition callback function, or be able to use this
* enable simultaneous transitions.  For example, you might want to transition the position with a linear transition, and it's scale with an ease-in-out transition
* optimize json and don't add defaulted attrs to it
* have a way to cancel events before they happen, like canceling dragmove or dragend
* .add(node1, node2, node3, node4)
* give ability to apply opacity to stroke and fill separately.
* loop transitions
* rewind transitions
* MSGesture and MSPointer events for IE10
* if you transition a node, and then move the node into another layer, the transition object node needs to be updated
* true multi touch
* full screen mode
* color transitions
* nodejs support