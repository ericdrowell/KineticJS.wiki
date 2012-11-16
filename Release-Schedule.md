## v4.1.0 Late November 2012
   * Enhancements
      * you can now create custom hit detection drawing algorithms with the drawBufferFunc attr
      * scene graph and buffer graph drawing performance have been greatly improved, especially for the  Image and Sprite shapes
      * Kinetic.Animation constructor now takes in a function and optional node, rather than a config object
      * Image.applyFilter() now takes in a required filter function, optional config object, and optional callback, rather than a config object that contained these three properties.

   * Pending
      * don't listen to events while dragging https://github.com/ericdrowell/KineticJS/pull/85
      * redo shadows.  create fillShadow and strokeShadow
      * problem with moveTo() https://github.com/ericdrowell/KineticJS/issues/70


      * need to add drawBuffer() and drawScene() methods to stage.  This will require special drawChildren methods
http://www.kineticjs.com/forum/viewtopic.php?f=8&t=921
      * make unit tests that cover simultaneous animations with start stop
      * group.toImage() may not be working correctly 
      * fill rotation
      * reinvestigate toImage API.  dont want it to be a config object
      * Container.remove() https://github.com/ericdrowell/KineticJS/issues/29 and https://github.com/ericdrowell/KineticJS/issues/143