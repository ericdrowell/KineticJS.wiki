## 4.3.0 Jan 06 2013
   Note: This release addresses all of the API changes that I've been wanting to make for awhile.  Therefore, it's very likely that you'll need to make changes to your existing application when upgrading.  Significant API changes have been made with Kinetic.Text attrs, shadow attrs, and fill attrs.
   * New Features
      * new Spline shape
      * new Blob shape
   * Enhancements
      * big changes to Kinetic.Text shape.  Rectangle component has been removed to simplify the API.  textFill is now fill, textStroke is now stroke, textStrokeWidth is now strokeWidth, and textShadow is now shadow.  If you want to have a rectangle behind the text, you need to group the text with a Kinetic.Rect shape.  Text fontSize units are now in pixels (used to be in points).  The lineHeight attr is now defaulted to 1 (used to be defaulted to 1.2).
      * drag and drop operations now automatically dynamically create a temporary top layer, and place nodes there for groups and shapes to greatly improve drag and drop performance.  When the drag and drop operation is completed, the layer is removed and the node is placed back into its container
      * cornerRadius attr moved to rect shape
      * when dragging and dropping, if the mouse goes outside of the stage, and then returns, the the drag and drop operation is no longer cancelled
      * shadow object attr has been flattened into shadowColor, shadowBlur, shadowOffset, and shadowOpacity attrs
      * It's now possible for shapes to extend other shapes
      * flattened fill attr object.
      * removed excessive lineDash warnings
   * Bug Fixes
      * toDataUrl now correctly counters pixel ratio scaling

## 4.3.1 Mid Feb 2013
   * Pending
      * js error when setting draggable to false on dragend event
      * need node.beforeDraw() and afterDraw() that maps to current layer.
      * decouple drag and drop logic from Stage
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