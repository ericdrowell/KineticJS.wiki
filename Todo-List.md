Here's my todo list of things that I plan on eventually supporting, in no particular order.  The items consist of ideas that I've had over time, bug reports, and enhancement requests.

* Canvas is no longer a util, move it to root dir
* add try catch to toDataURL in case it fails due to security
* investigate CDN - look into cloudflare http://cdnjs.com/
* fill rotation
* investigate using the module pattern with cached methods to improve instantiation performance
* encapsulate namespaces to reduce file size (don't have to use Kinetic.XXX everywhere, which can't be minified)
* off() should not remove special kinetic listeners like mousedown.kinetic and widthChange.kinetic
* attach custom clipping function to a node via setClippingFunction() which clips portions of the node
* reinvestigate toImage API and also shape caching usage.  Would rather use two params instead of a config object
* shear transform attr
* event object continues to bubble past the canvas when cancelBubble = true
* investigate AMD support
* replace all double quotes with single quotes for consistency
* new Arc shape
* new Wedge shape
* new Ring shape
* new Spline shape
* new Triangle shape
* reinvestigate text letter wrapping with box width shrinks.  it seems to overflow outside of the bounds sometimes
* rect rounded corners can accept an array.  images should also be able to use rounded corners
* mousewheel click and scroll support   
* investigate adding stage management methods to the Kinetic namespace
* sprite should have applyFilter and createImageBuffer methods that inherit from Image
* add() should work like moveTo() if the node has already been added to stage
* Figure out a clean way to support groupings of nodes that can have other nodes in between them - may need to rethink z-index
* change evt.shape to evt.targetShape
* Investigate static Sprites using the Sprite class
* name property should accept multiple names delimited by a space.  e.g. name: 'foo bar test' 
* problem with crop and scaling
* startDrag method to initiate drag and drop without mousing down first.  would also need stopDrag		
* skew transform										
* cloak and uncloak methods to hide and show shapes while still listening.  or have a listening type, cloak, ghost, or normal
* toImage() and toDataURL() should also be able to accept x and y to define top left corner position
* transitionTo rotationDeg doesn't work
* set clipping area to layer for drawing performance with Layer property clip
* transitionTo should convert data types (i.e. radius, scale, etc)
* use getBlah() instead of attrs.blah internally in the code.  someone requested it because they overwrote a getter method which isn't getting applied internally.
* consider passing node to transition callback function
* enable simultaneous transitions.  For example, you might want to transition the position with a linear transition, and it's scale with an ease-in-out transition
* optimize json and don't add defaulted attrs to it
* optimize event handlers by setting them to outer functions, not inner functions (for performance reasons)
* have a way to cancel events before they happen, like canceling dragmove or dragend
* .add(node1, node2, node3, node4)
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