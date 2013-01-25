## 4.3.2 Late Feb 2013
   * Pending
      * add mozDash and webkitLineDash support
      * appears to be a problem with .get() when trying to select children of the parent of a node that is being dragged and dropped, with dragOnTop = true.  https://github.com/ericdrowell/KineticJS/issues/241
      * accidentally passing context into fill() https://github.com/ericdrowell/KineticJS/issues/244
      * problem with gradient double shadow https://github.com/ericdrowell/KineticJS/issues/232
      * new once() method
      * destroy() needs to also remove event handlers, ids, names, etc.
      * drag and drop event weirdness https://github.com/ericdrowell/KineticJS/issues/192#issuecomment-11636922
      * TextPath shadows don't work
      * change setAttr to _setAttr.  new setAttr will call setter, which in turn uses _setAttr
      * shear transform, credit Daniel Kur
      * remove beforeDraw and afterDraw method.  fire a draw event instead that bubbles and captures
      * transitionTo config object should hook into special data type setters.  e.g. should be able to transition points attr with an array
      * drag events should bubble
      * need to cache text metrics if possible, IE9 renders text very slowly https://github.com/ericdrowell/KineticJS/issues/168
      * toDataURL() needs to handle case where no layer has been added https://github.com/ericdrowell/KineticJS/pull/159
      * reinvestigate text letter wrapping with box width shrinks.  it seems to overflow outside of the bounds sometimes
      * investigate Sprite image hit region using an image source with transparent pixels
      * text vertical align (have to get this in because a lot of people need it)
      * off() with no param should remove all listeners

## 4.3.3 Late Mar 2013
   * Pending
      * TextBox plugin
      * move TextPath to a plugin
      * option to disable text wrap
      * Pie chart plugin
      * asyncDraw attr which enables developers to declare if all drawings should hook into the async drawing engine or not
      * Anchor plugins
      * investigate custom fonts
      * create memory test page and make sure that node removal reduces memory footprint
      * decouple drag and drop logic from Stage
      * investigate pixel ratio performance
      * moveTo() needs to reassign animation nodes
      * investigate true collision detection.  Lots of people need this
      * include pixel ratio scale with transformation construction
      * auto shape caching with autoCache attr
      * new SpriteSheet Plugin
      * enhance AMD support by wrapping entire Kinetic namespace in define()
      * animations keep running after changing tabs https://github.com/ericdrowell/KineticJS/issues/179
      * off() should not remove special kinetic listeners like mousedown.kinetic and widthChange.kinetic
    