## v4.1.0 Late November 2012
   * New Features
      * you can now create custom hit detection drawing algorithms by setting the drawHitFunc attr
      * stage now has access to drawScene() and drawHit() methods
      * Shape constructors now accept custom drawFunc and drawHitFunc properties
   * Enhancements  
      * scene, hit, and buffer graph drawing performance have been greatly improved, especially for the  Image and Sprite shapes  
      * Improved drag and drop performance by skipping hit func redraws on drag move
      * Kinetic.Animation constructor now takes in a function and optional node, rather than a config object
      * Image.applyFilter() now takes in a required filter function, optional config object, and optional callback, rather than a config object that contained these three properties.

   * Pending
      * Text should use Rect drawing method for box
      * need a way to easily handle fill and stroke shadows for custom draw funcs with multiple paths
      * problem with moveTo() https://github.com/ericdrowell/KineticJS/issues/70
      * make unit tests that cover simultaneous animations with start stop
      * fill rotation
      * Container.remove() https://github.com/ericdrowell/KineticJS/issues/29 and https://github.com/ericdrowell/KineticJS/issues/143