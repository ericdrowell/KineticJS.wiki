## v4.1.0 Late November 2012
   * New Features
      * you can now create custom hit detection drawing algorithms by setting the drawHitFunc attr
      * stage now has access to drawScene() and drawHit() methods
      * Shape constructors now accept custom drawFunc and drawHitFunc properties
      * new textShadow attr
      * new fillStroke() method which fills, strokes, and applies shadows to the current path
   * Enhancements  
      * scene, hit, and buffer graph drawing performance have been greatly improved, especially for the  Image and Sprite shapes  
      * Improved drag and drop performance by skipping hit func redraws on drag move
      * Kinetic.Animation constructor now takes in a function and optional node, rather than a config object
      * Image.applyFilter() now takes in a required filter function, optional config object, and optional callback, rather than a config object that contained these three properties.
   * Pending
      * problem with moveTo() https://github.com/ericdrowell/KineticJS/issues/70
      * Container.remove() https://github.com/ericdrowell/KineticJS/issues/29 and https://github.com/ericdrowell/KineticJS/issues/143

## v4.1.1 Mid December 2012
   * Pending
      * new Wedge shape
      * new Arc shape
      * AMD support
      * static sprite sheets
      * built-in image caching investigation
      * pixel ratio investigation