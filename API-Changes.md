## v2.x to v3.x

* **Change** - The parameter list for `Generator.prototype.getSVG` changed. The signature is now `documentId, layerId, settings`, and `settings` is an object that takes optional parameters. At this time, the only optional parameter is a single float: `scale`, which specifies a factor by which to scale the SVG relatively (1.0 for 100%). The old signature was `layerId, scale`, where `scale` was an optional float (equivalent in functionality to `settings.scale`).

* **Addition** - A `version` property was added to `Generator.prototype`, which can be used to retrieve the version of generator-core (as a semver string).

* **Addition** - `Generator.prototype.getPhotoshopExecutableLocation` was added. See documentation in the source code for differences between this method and `Generator.prototype.getPhotoshopPath`.

* **Addition** - `Generator.prototype.getOpenDocumentIDs` was added. It returns a promise that resolves to an array of all open document IDs.

* **Addition** - `Generator.prototype.getLayerShape` was added. It returns a promise that resolves to an object detailing path data on the specified layer.

* **Addition** - Generator now passes a `Logger` object in the `init` call to plugins. (The signature for `init` in plugins is now `init(generator, config, logger)`). The logger object has the standard `debug`, `info`, `warn/warning`, and `error` logging methods that do string formatting exactly like their `console` counterparts. In addition, log messages will be printed to stdout prefixed by the plugin they came from and the code location of the log call. Log level can be configured through the LoggerManger object, which is created in generator.js, and which can be accessed through the `manager` property on any `Logger` object. See [logging.js](https://github.com/adobe-photoshop/generator-core/blob/master/lib/logging.js) for more information.

## v1.x to v2.x

* **Change** - `Generator.prototype.saveLayerToSVGFile` was removed, and `Generator.prototype.getSVG` was added in its place (with slightly different API -- it no longer saves the SVG file to disk)
