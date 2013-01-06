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
      * remove layer bug https://github.com/ericdrowell/KineticJS/issues/29#issuecomment-11932081
      * investigate remove() and make sure all references are removed.  This method may require a redesign because it's having a lot of problems. 
      * create memory test page and make sure that node removal reduces memory footprint
      * enhance AMD support by wrapping entire Kinetic namespace in define()
      * replace all double quotes with single quotes for consistency
      * reinvestigate text letter wrapping with box width shrinks.  it seems to overflow outside of the bounds sometimes
      * animations keep running after changing tabs https://github.com/ericdrowell/KineticJS/issues/179
      * off() should not remove special kinetic listeners like mousedown.kinetic and widthChange.kinetic
      * investigate Sprite image hit region using an image source with transparent pixels

## 4.3.2 Mid Mar 2013
   * Pending
      * asyncDraw attr which enables developers to declare if all drawings should hook into the async drawing engine or not
      * Anchor plugins