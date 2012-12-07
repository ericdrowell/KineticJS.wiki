## v4.1.3 Mid December 2012
   * New Features
      * new Wedge shape
      * AMD support
   * Pending 
      * static sprite sheets
      * built-in image caching investigation
      * pixel ratio investigation
      * each animation should contain its own time and timeDiff property.  The object passed into the user defined function will contain properties from the global frame object and the local animation time object.  This will fix issues with start and stop
      * make unit tests that cover simultaneous animations with start stop
      * investigate Sprite image hit region using an image source with transparent pixels
      * remove inside on() causes JS error https://github.com/ericdrowell/KineticJS/issues/169
      * create memory test page and make sure that node removal reduces memory footprint
      * remove custom dash array logic from Line.  Hook into canvas dashArray property instead.  Introduce new property which will enable splines, such as curvyness: 3.5


## 4.1.4 Mid Jan 2012
   * Pending
      * leverage setLineDash for browsers that support it
      * new Arc shape
      * fill rotation
      * replace all double quotes with single quotes for consistency
      * reinvestigate text letter wrapping with box width shrinks.  it seems to overflow outside of the bounds sometimes
      * animations keep running after changing tabs https://github.com/ericdrowell/KineticJS/issues/179
      * off() should not remove special kinetic listeners like mousedown.kinetic and widthChange.kinetic