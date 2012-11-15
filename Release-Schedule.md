## v4.1.0 Late November 2012
   * Enhancements
      * you can now create custom hit detection drawing algorithms with the drawBufferFunc attr
      * scene graph and buffer graph drawing performance have been greatly improved, especially for the Image and Sprite shapes
   * Pending
      * redo shadows.  create fillShadow and strokeShadow
      * problem with moveTo() https://github.com/ericdrowell/KineticJS/issues/70
      * investigate using the module pattern with cached methods to improve instantiation performance
      * encapsulate namespaces and create variable cache to improve performance
      * change Animation API.  It would be much more natural to pass in a function and node rather than config object
      * off() should not remove special kinetic listeners like mousedown.kinetic and widthChange.kinetic
      * need to add drawBuffer() and drawScene() methods to stage.  This will require special drawChildren methods
http://www.kineticjs.com/forum/viewtopic.php?f=8&t=921
      * make unit tests that cover simultaneous animations with start stop
      * group.toImage() may not be working correctly 
      * fill rotation
      * reinvestigate applyFilter apply.  don't want it to be a config object
      * reinvestigate toImage API.  dont want it to be a config object
      * Container.remove() https://github.com/ericdrowell/KineticJS/issues/29 and https://github.com/ericdrowell/KineticJS/issues/143