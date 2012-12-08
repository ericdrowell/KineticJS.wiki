## v4.1.3 Late December 2012
   * New Features
      * new Wedge shape
      * AMD support
      * Fill patterns can now be translated, rotated, scaled, and offset, similarly to nodes
   * Pending 
      * pixel ratio investigation
      * each animation should contain its own time and timeDiff property.  The object passed into the user defined function will contain properties from the global frame object and the local animation time object.  This will fix issues with start and stop
      * make unit tests that cover simultaneous animations with start stop
      * investigate Sprite image hit region using an image source with transparent pixels
      * remove inside on() causes JS error https://github.com/ericdrowell/KineticJS/issues/169
      * remove custom dash array logic from Line.  Hook into canvas dashArray property instead.  This is to prepare for the spline feature in next release 
      * toDataURL() needs to handle case where no layer has been added https://github.com/ericdrowell/KineticJS/pull/159

## 4.1.4 Late Jan 2012
   * Pending
      * new SpriteSheet Plugin
      * Introduce new property which will enable splines, such as curviness: 3.5
      * create memory test page and make sure that node removal reduces memory footprint
      * new Arc shape
      * replace all double quotes with single quotes for consistency
      * reinvestigate text letter wrapping with box width shrinks.  it seems to overflow outside of the bounds sometimes
      * animations keep running after changing tabs https://github.com/ericdrowell/KineticJS/issues/179
      * reinvestigate toImage API and also shape caching usage.  Would rather use two params instead of a config object.  Need to be able to define x and y position
      * off() should not remove special kinetic listeners like mousedown.kinetic and widthChange.kinetic