## 4.3.2 Early Feb 2013
   * New Features
      * New enabler and disabler functions for shape attributes that can be used toggle properties on and off, such as fill, stroke, shadow, and dashArray.  The new respective attributes are fillEnabled, strokeEnabled, shadowEnabled, and dashArrayEnabled.  The new enabler and disabler methods are enableFill(), disableFill(), enableStroke(), disableStroke(), enableShadow(), disableShadow(), enableDashArray(), disableDashArray()
   * Enhancements
      * When both a node and one of its ancestors are draggable, the node will now have priority over the ancestor.  For example, when both the stage and a shape are draggable, and you drag and drop the shape, just the shape will move.  When you drag and drop the stage, the whole stage will move.
      * drag and drop completes when a mouseup or touchend event is detected anywhere on the page.  This means that when dragging a node, a user can mouseout of the stage, mouse back in, and the drag and drop will continue.  If a user mouses up outside of the stage, the drag and drop will end.
      * dynamic drag layer now does deep copy for Groups and Layers when reconstructing Node tree
      * added line dash support for Firefox and Safari (Thanks nokturnal!)
   * Bug Fixes
      * shadows are now correctly applied to shapes with pattern or gradient fills.
      * TextPath shadows now work correctly
      * drag and drop dragend event is now fired after drag and drop animation is stopped
      * mouseup and click events now work correctly after dragging and dropping
   * Pending
      * setting a fill type should clear out the other fill types https://github.com/ericdrowell/KineticJS/issues/242#issuecomment-13137819
      * mouseleave isn't working https://github.com/ericdrowell/KineticJS/issues/262

## 4.3.3 Early Mar 2013
   * Pending
      * destroy() needs to also remove event handlers, ids, names, etc.
      * id hash value should be an array, not a single value. This has several benefits, and fixes dynamic drag layer issue with layer ids.
      * transition callback is executed before all Tweens are finished https://github.com/ericdrowell/KineticJS/issues/261
      * JS error when dragging from one stage into another stage
      * moveTo() needs to reassign animation nodes
      * toDataURL generates black background for jpg mimetype (this was fixed before).  Moved the manual tests to unit tests.  Will need to update these tests as well
      * stage.hide() doesn't work.  already setup unit test
      * investigate true collision detection.  Lots of people need this
      * transitionTo config object should hook into special data type setters.  e.g. should be able to transition points attr with an array
      * need to cache text metrics if possible, IE9 renders text very slowly https://github.com/ericdrowell/KineticJS/issues/168
      * toDataURL() needs to handle case where no layer has been added https://github.com/ericdrowell/KineticJS/pull/159
      * reinvestigate text letter wrapping with box width shrinks.  it seems to overflow outside of the bounds sometimes
      * investigate Sprite image hit region using an image source with transparent pixels
      * text vertical align (have to get this in because a lot of people need it)
      * investigate custom fonts
      * shear transform, credit Daniel Kur
      * drag events should bubble
      * off() with no param should remove all listeners
      * change setAttr to _setAttr.  new setAttr will call setter, which in turn uses _setAttr
      * remove beforeDraw and afterDraw method.  fire a draw event instead that bubbles and captures

## 4.3.4 Early Apr 2013
   * Pending
      * TextBox plugin
      * Kinetic.Plugins.Tooltip
      * move TextPath to a plugin
      * option to disable text wrap
      * Pie chart plugin
      * asyncDraw attr which enables developers to declare if all drawings should hook into the async drawing engine or not
      * Anchor plugins
      * create memory test page and make sure that node removal reduces memory footprint
      * decouple drag and drop logic from Stage
      * include pixel ratio scale with transformation construction
      * auto shape caching with autoCache attr
      * new SpriteSheet Plugin
      * enhance AMD support by wrapping entire Kinetic namespace in define()
      * animations keep running after changing tabs https://github.com/ericdrowell/KineticJS/issues/179
      * remove all cases of kineticjs specific listeners if possible.  otherwise I need to tweak the off() method such that kineticjs specific listeners aren't removed
      * investigate pixel ratio performance
      * color transitions
      * nodejs support

## Eventually
   * Pending
      * attach custom clipping function to a node via setClippingFunction() which clips portions of the node
      * new once() method
      * accelerated canvas support https://github.com/ericdrowell/KineticJS/issues/225
      * keep size in proportion attr, e.g. keepProportions
      * new Arc shape
      * create special setters for attrs containing type conversions like point, size, and rotation attrs
      * Text vertical align
      * investigate using the module pattern with cached methods to improve instantiation performance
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
      * touchHold event