## 4.3.1 Mid Jan 2013
   * New features
      * added new dragOnTop attr to enable or disable moving the node to a temp top layer when dragging
   * Bug fixes
      * drag and drop no longer flickers on mobile devices
      * setting draggable=false on dragend no longer throws a JS error
   * Enhancements
      * removed 60fps fixed framerate logic for drag and drop.  Drag and drop now utilizes a dynamic frame rate
      * points attr now supports an array of arrays (thanks Arthaey Angosii!)
   * Pending
      * new Node destroy() method which removes and destroys a node. Also does a better a job of removing references to the node
      * remove() method now only detaches a node from the stage, it no longer destroys it.  This means that you can also re add a node via the add() method after you've removed it
      * Kinetic.Animation() second parameter must be a stage, layer, or undefined.  It can no longer be a group or shape
      * change getDOM() to getContent()
      * remove layer bug https://github.com/ericdrowell/KineticJS/issues/29#issuecomment-11932081
      * investigate remove() and make sure all references are removed.  This method may require a redesign because it's having a lot of problems. 
      * make sure stage.remove() is working correctly
      

## 4.3.2 Late Feb 2013
   * Pending
      * text vertical align (have to get this in because a lot of people need it)
      * shear transform, credit Daniel Kur
      * create memory test page and make sure that node removal reduces memory footprint
      * remove beforeDraw method
      * transitionTo config object should hook into special data type setters
      * drag events should bubble
      * need node.beforeDraw() and afterDraw() that maps to current layer.
      * decouple drag and drop logic from Stage
      * investigate pixel ratio performance
      * moveTo() needs to reassign animation nodes
      * investigate true collision detection.  Lots of people need this
      * include pixel ratio scale with transformation construction
      * need to cache text metrics if possible, IE9 renders text very slowly https://github.com/ericdrowell/KineticJS/issues/168
      * auto shape caching with autoCache attr
      * new SpriteSheet Plugin
      * toDataURL() needs to handle case where no layer has been added https://github.com/ericdrowell/KineticJS/pull/159
      * enhance AMD support by wrapping entire Kinetic namespace in define()
      * reinvestigate text letter wrapping with box width shrinks.  it seems to overflow outside of the bounds sometimes
      * animations keep running after changing tabs https://github.com/ericdrowell/KineticJS/issues/179
      * off() should not remove special kinetic listeners like mousedown.kinetic and widthChange.kinetic
      * investigate Sprite image hit region using an image source with transparent pixels

## 4.3.3 Late Mar 2013
   * Pending
      * Pie chart plugin
      * asyncDraw attr which enables developers to declare if all drawings should hook into the async drawing engine or not
      * Anchor plugins
      * investigate custom fonts