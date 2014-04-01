## v1.x to v2.x

* `Generator.prototype.saveLayerToSVGFile` was removed, and `Generator.prototype.getSVG` was added in its place (with slightly different API -- it no longer saves the SVG file to disk)

## v2.x to v3.x

* The parameter list for `Generator.prototype.getSVG` changed. The signature is now `documentId, layerId, settings`, and `settings` is an object that takes optional parameters. At this time, the only optional parameter is a single float: `scale`, which specifies a factor by which to scale the SVG relatively (1.0 for 100%). The old signature was `layerId, scale`, where `scale` was an optional float (equivalent in functionality to `settings.scale`).

* A `version` property was added to `Generator.prototype`, which can be used to retrieve the version of generator-core (as a semver string).

* `Generator.prototype.getPhotoshopExecutableLocation` was added. See documentation in the source code for differences between this method and `Generator.prototype.getPhotoshopPath`.

* `Generator.prototype.getOpenDocumentIDs` was added. It returns a promise that resolves to an array of all open document IDs.

* `Generator.prototype.getLayerShape` was added. It returns a promise that resolves to an object detailing path data on the specified layer.

