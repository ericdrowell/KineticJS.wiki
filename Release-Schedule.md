## 4.3.0 Mid Jan 2013
   Note: This release addresses all of the API changes that I've been wanting to make for awhile.  Therefore, it's very likely that you'll need to make changes to your existing application when upgrading.
   * New Features
      * new eachAncestor() Node method which makes it easy to iterate through ancestor nodes
   * Enhancements
      * drag and drop operations now automatically dynamically create a temporary top layer, and place nodes there for groups and shapes to greatly improve drag and drop performance.  When the drag and drop operation is completed, the layer is removed and the node is placed back into its container
      * cornerRadius attr moved to rect shape
      * when dragging and dropping, if the mouse goes outside of the stage, and then returns, the the drag and drop operation is no longer cancelled
   * Bug Fixes
      * toDataUrl now correctly counters pixel ratio scaling
   * Pending
      * leverate new eachAncestor method in Node
      * decouple drag and drop logic from Stage
      * animation node should be layer or nothing.  Don't allow any node type.
      * stroke attr object flattened
      * fill attr object flattened
      * text fill and stroke properties now apply to the text, not a box behind the text.  If devs want a box behind the text, they will need to use a group that combines text and rect
      * reverse offset attr notation (at times it seems backwards)
      * Introduce new property which will enable splines, such as curviness: 3.5
      
## 4.3.1 Mid Feb 2013
   * Pending
      * investigate drag and drop performance again.  There's got to be a way to make it snappier.  perhaps speed up the frame rate at the beginning of a drag and drop, and then switch to the request anim frame
      * investigate pixel ratio performance
      * add getContent() alias to getDOM();  deprecate getDOM()
      * moveTo() needs to reassign animation nodes
      * investigate true collision detection.  Lots of people need this
      * include pixel ratio scale with transformation construction
      * need to cache text metrics if possible, IE9 renders text very slowly https://github.com/ericdrowell/KineticJS/issues/168
      * auto shape caching with autoCache attr
      * new SpriteSheet Plugin
      * toDataURL() needs to handle case where no layer has been added https://github.com/ericdrowell/KineticJS/pull/159
      * investigate remove() and make sure all references are removed      
      * create memory test page and make sure that node removal reduces memory footprint
      * enhance AMD support by wrapping entire Kinetic namespace in define()
      * new Arc shape
      * replace all double quotes with single quotes for consistency
      * reinvestigate text letter wrapping with box width shrinks.  it seems to overflow outside of the bounds sometimes
      * animations keep running after changing tabs https://github.com/ericdrowell/KineticJS/issues/179
      * off() should not remove special kinetic listeners like mousedown.kinetic and widthChange.kinetic
      * investigate Sprite image hit region using an image source with transparent pixels

## 4.3.2 Mid Mar 2013
   * Pending
      * asyncDraw attr which enables developers to declare if all drawings should hook into the async drawing engine or not
      * Anchor plugins