## v4.1.3 Mid December 2012
   * New Features
      * new Wedge shape
   * Pending
      * new Arc shape
      * AMD support
      * static sprite sheets
      * built-in image caching investigation
      * pixel ratio investigation
      * each animation should contain its own time and timeDiff property.  The object passed into the user defined function will contain properties from the global frame object and the local animation time object.  This will fix issues with start and stop
      * make unit tests that cover simultaneous animations with start stop
      * finish wrapping modules with anonymous function
      * remove buffer white lists from Global
      * investigate Sprite image hit region using an image source with transparent pixels
      * remove inside on() causes JS error https://github.com/ericdrowell/KineticJS/issues/169