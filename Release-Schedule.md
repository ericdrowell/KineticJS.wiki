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
   * Bug Fixes
      * when node.remove() is called, parent property is unset

## v4.1.1 Mid December 2012
   * Pending
      * new Wedge shape
      * new Arc shape
      * AMD support
      * static sprite sheets
      * built-in image caching investigation
      * pixel ratio investigation
      * each animation should contain its own time and timeDiff property.  The object passed into the user defined function will contain properties from the global frame object and the local animation time object.  This will fix issues with start and stop
      * make unit tests that cover simultaneous animations with start stop