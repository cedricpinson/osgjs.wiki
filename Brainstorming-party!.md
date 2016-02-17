The idea behind this document is to add proposals to improve osgjs till the end of February 2016. Then we will discuss, prioritize and purge the proposals to try to implement the more interesting/reasonable ones. 

### Performance improvements
* Improve graph traversals
* ....

### New developments
* Support for different formats( geoJson, kml, glTF3D, user-defined... ). The idea is to implement some kind of plugin system OSG-like
* Support for different webGL versions ( as webGL2 is already here! )
* Implement OverlayNode

### Code refactors
* Manipulator/event handling refactor: support for event handling decoupled from manipulators. Clean up and do it more OSG-like.
* ...

### Miscellaneous
* Documentation really needs a bit of love.
* Redo example landing page as it is unusable now( it has too much glcontexts active, it hangs ). 
* Remove branch develop, and develop in master branch
* Coding Style: are we going to use eslint finally?
