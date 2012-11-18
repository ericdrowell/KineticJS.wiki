## v4.1.0 Late November 2012
   * Enhancements
      * you can now create custom hit detection drawing algorithms with the drawBufferFunc attr
      * scene graph and buffer graph drawing performance have been greatly improved, especially for the  Image and Sprite shapes
      * Improved drag and drop performance by skipping buffer redraws on drag move https://github.com/ericdrowell/KineticJS/pull/85
      * Kinetic.Animation constructor now takes in a function and optional node, rather than a config object
      * Image.applyFilter() now takes in a required filter function, optional config object, and optional callback, rather than a config object that contained these three properties.
      

   * Pending
      * create separate draw and drawBuffer code paths to improve performance
      * need to add drawBuffer() and drawScene() methods to stage.  This will require special drawChildren methods
      * go ahead and make sure Shape constructor doesn't overwrite a user defined drawFunc.
      * need a way to easily handle fill and stroke shadows for custom draw funcs with multiple paths
      * problem with moveTo() https://github.com/ericdrowell/KineticJS/issues/70
      * make unit tests that cover simultaneous animations with start stop
      * fill rotation
      * Container.remove() https://github.com/ericdrowell/KineticJS/issues/29 and https://github.com/ericdrowell/KineticJS/issues/143