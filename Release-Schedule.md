## v4.1.2 Tonight
   * Bug Fixes
      * changed createImageBuffer() to createImageHitRegion() for consistency
      * createImageHitRegion() now correctly renders the hit graph for images with transparent pixels
      * Image hit drawing functions now correctly render the image stroke
      * added Kinetic warning for cases when toDataURL() fails due to security error

## v4.1.3 Mid December 2012
   * Pending
      * new Wedge shape
      * new Arc shape
      * AMD support
      * static sprite sheets
      * built-in image caching investigation
      * pixel ratio investigation
      * leverage setLineDash for browsers that support it
      * each animation should contain its own time and timeDiff property.  The object passed into the user defined function will contain properties from the global frame object and the local animation time object.  This will fix issues with start and stop
      * make unit tests that cover simultaneous animations with start stop
      * finish wrapping modules with anonymous function
      * remove buffer white lists from Global