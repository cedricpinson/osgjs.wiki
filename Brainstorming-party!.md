The idea behind this document is to add proposals to improve osgjs till the end of February 2016. Then we will discuss, prioritize and purge the proposals to try to implement the more interesting/reasonable ones. 

### Performance improvements
* Improve graph traversals ( cache partially result of traversals )
* Limit GC, recycle memory
more details https://github.com/cedricpinson/osgjs/wiki/Performance-Todo-list

### New developments
* Support for different formats( geoJson, kml, glTF3D, user-defined... ). The idea is to implement some kind of plugin system OSG-like
* Support for different webGL versions ( as webGL2 is already here! )
* Support for Multiple Render Targets ( webGL2 ) and/or WEBGL_draw_buffers ( webGL1)
* Support for immutable texture per default (gl.texStorage2D) instead of gl.texImaage2D ( webGL2 ) as texture resize case is the least frequent
* Implement OverlayNode

### Code refactors
* Manipulator/event handling refactor: support for event handling decoupled from manipulators. Clean up and do it more OSG-like.
* Light refactor should be good idea, but it's not clear how far we should differ from osg. OSG has one class for ponctual based Light. Clearly it's not flexible to add custom lights.
* The ON|OFF with StateSet.setAttributeAndModes( attribute, ON|OVERRIDE ) is not honored correctly. [Here](https://github.com/cedricpinson/osgjs/issues/258) a proposition of how to implement it

### Miscellaneous
* Documentation really needs a bit of love.
* Add static type definition like flowtype or typescript? 
* Redo example landing page as it is unusable now( it has too many glcontexts active ). 
* Remove branch develop, and develop in master branch
* Coding Style: are we going to use eslint finally?
