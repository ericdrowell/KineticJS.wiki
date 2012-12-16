## v4.2.0 Late December 2012
   * New Features
      * pixel ratio optimization to sharpen text and image rendering on devices with a pixel ratio > 1
      * new Wedge shape
      * AMD support
      * Fill patterns can now be translated, rotated, scaled, and offset, similarly to nodes
      * KineticJS is now hosted on a CDN which means you can hotlink to the download url and still get wicked fast http responses.
   * Enhancements
      * shape draw functions are now passed a Canvas renderer, not a canvas context.  If your application uses custom shapes, please be sure to check out the custom shape tutorial to see what changes will need to be made.
      * moved dashArray attr to Shape level.  Dash arrays are now rendered using the canvas API setLineDash() method, which enables dashed lines for any type of stroke, not just straight lines.  This was also done in preparation for the new spline feature for the next release.  Since not all browsers support dash arrays at the moment, a warning will be issued when trying to render a dash array in a browser which hasn't implemented it yet
      * toImage() now accepts x and y params so that you can define the cache rectangle position
   * Bug Fixes
      * toImage() now works correctly with the stage and layers
      * animation frame object time, timeDiff, and lastTime properties are now updated correctly when multiple animations are running at the same time.
      * nodes are now correctly removed in cases where node.remove() is called from a mousedown or click handler on self, and the node is draggable

## 4.2.1 Late Jan 2013
   * Pending
      * new stroke object, which contains color, width, dashArray, and line cap properties
      * include pixel ratio scale with transformation construction
      * need to cache text metrics if possible, IE9 renders text very slowly https://github.com/ericdrowell/KineticJS/issues/168
      * auto shape caching with autoCache attr
      * new SpriteSheet Plugin
      * toDataURL() needs to handle case where no layer has been added https://github.com/ericdrowell/KineticJS/pull/159
      * Introduce new property which will enable splines, such as curviness: 3.5
      * investigate remove() and make sure all references are removed      
      * create memory test page and make sure that node removal reduces memory footprint
      * enhance AMD support by wrapping entire Kinetic namespace in define()
      * new Arc shape
      * replace all double quotes with single quotes for consistency
      * reinvestigate text letter wrapping with box width shrinks.  it seems to overflow outside of the bounds sometimes
      * animations keep running after changing tabs https://github.com/ericdrowell/KineticJS/issues/179
      * off() should not remove special kinetic listeners like mousedown.kinetic and widthChange.kinetic
      * investigate Sprite image hit region using an image source with transparent pixels

## 4.2.2 Late Feb 2013
   * Pending
      * asyncDraw attr which enables developers to declare if all drawings should hook into the async drawing engine or not