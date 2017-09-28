Follow these steps to create a new stable hotspot release:

- ensure tests pass locally
- ensure CI passes tests and build
- ensure AppImage can be generated
- bump `HOTSPOT_VERSION_*` in root `CMakeLists.txt`
- Make sure copyright year is updated on all files (Krazy checks almost all files for copyright, but not quite all of them)
- Fix all compile warnings
- Fix all Krazy warnings (excluding style warnings)
- create new `x.y` branch
- wait for Travis to finish building the branch
- test the AppImage
- if everything is fine, create a tag
- TODO: figure out how to sign the AppImage
- add a release to GitHub, attach the AppImage there
- add source tarballs that include the `hotspot-perfparser` submodule
- add source tarballs for the `hotspot-perfparser` submodule
- write a release announcement, highlight the new features