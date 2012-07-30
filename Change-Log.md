## v3.10.4 Jul 22 2012 (Current)
Shape caching, filter support, enhancements, and bug fixes


* New Features
   * new toImage() method converts any node into an image for the purpose of caching which can greatly improve drawing performance (as much as 4x faster for simple shapes)
   * new applyFilter() method which enables you to apply filter logic to images (e.g. grayscale, inverting colors, etc.)
   * on attr change handler event object now contains oldVal and newVal property

* Enhancements
   * toDataURL can now be used synchronously with layers, groups, and shapes. Stage toDataURL() is still asynchronous
   * saveData() has changed to saveImageData(), and clearData() has changed to clearImageData()
   * saveImageData() and clearImageData() now work with any node, including the stage, layers, and groups
   * new on beforeAttrChange event handler which fires immediately before setting an attribute (in contrast to on attrChange, which fires immediately after an attr is updated)
   * custom shapes draw functions are now passed a context to draw onto.

* Bug fixes
   * getTransform() now takes into account center offset which fixes a bug related to the getAbsoluteTransform method not working correctly when parent nodes had an offset (Thanks Vijai!)
   * the stage ids and names hashes are now updated correctly whenever a node's id or name changes (thanks Andreas Gerstmayr for getting this started!)
   * Image getWidth() and getHeight() now correctly return width and height regardless if the width and height were set or not during instantiation
   * getContentPosition now correctly takes into account CSS styling (Thanks Yannick!)