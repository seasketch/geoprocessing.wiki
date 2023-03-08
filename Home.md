Table of Contents

* [Concepts](Concepts)
* [Tutorials](Tutorials)
* [Tips and Tricks](Tipsandtricks)
* [Extending](Extending)
* [Architecture](Architecture)
* [Contributing](Contributing)

* [API Docs](https://seasketch.github.io/geoprocessing/api)
* [UI Component Library](https://seasketch.github.io/geoprocessing/storybook)

# License

<a rel="license" href="http://creativecommons.org/licenses/by-sa/4.0/"><img alt="Creative Commons License" style="border-width:0" src="https://i.creativecommons.org/l/by-sa/4.0/88x31.png" /></a><br />This work is licensed under a <a rel="license" href="http://creativecommons.org/licenses/by-sa/4.0/">Creative Commons Attribution-ShareAlike 4.0 International License</a>

# Features

* Cloud-native serverless architecture
* Plug-and-play with SeaSketch platform
* End-to-end support and use of [Typescript](https://www.typescriptlang.org/)
* Project generator with templates and built-in commands for common project tasks
* Library of [React](https://reactjs.org/) UI components ready to add to reports.
* [Docker workspace](https://hub.docker.com/u/seasketch) preloaded with open source geo tools for data preparation.
* Supports extended GeoJSON feature types called Sketches and SketchCollections suited to collaborative spatial planning
* Uses cloud-optimized techniques for storing and retrieving large datasets over a network including [Flatgeobuf](https://flatgeobuf.org/), [Cloud-optimized GeoTIFFs (COGs)](https://www.cogeo.org/), and [subdivision](https://github.com/seasketch/union-subdivided-polygons).
* Toolbox of geoprocessing functions utilizing [Turf JS](http://turfjs.org/), [Geoblaze](https://geoblaze.io/), [Simple Statistics](https://simplestatistics.org/).
* [Templates](#Templates) for common planning use cases that can be installed into your project.
* Cloud-native serverless architecture using [AWS Cloud Formation](https://aws.amazon.com/cloudformation/), with automated provisioning and migration as a project evolves.
* APIs for accessing project resources and integration including REST, Web Socket, and IFrame postMessage.

# 3rd Party Building Blocks

You will interact with a number of building blocks when creating a `geoprocessing` project, many of which are 3rd party software and services. The main building blocks include:

* [Github](https://github.com/seasketch/geoprocessing) - hosts the `geoprocessing` code repository.  It's also the recommended place to host your geoprocessing project.
* [NPM](https://www.npmjs.com/package/@seasketch/geoprocessing) - the Node Package Manager or NPM, hosts the `geoprocessing` Javascript package and allows it to be installed on your computer. It consists of an online repository for hosting Javascript packages, and a client library that is bundled with NodeJS on your local computer.
* [NodeJS](https://nodejs.org/en/) - an open source, cross-platform Javascript environment that allows Javascript code to be run on your computer.  The `geoprocessing` framework is written almost entirely in Typescript, which is converted to Javascript.  Every time you run a geoprocessing command, NodeJS is what is used behind the scenes to execute it.
* [Docker hub](https://hub.docker.com/repository/docker/seasketch) - Docker Hub is a container image registry.  Container images are lightweight, standalone, executable packages of software that include everything needed to be self-sufficient: code, runtime, system tools, system libraries and settings.  Docker Hub publishes the `geoprocessing` docker container images including `geoprocessing-workspace` and `geoprocessing-db`, which together provide a full suite of geospatial software needed by the geoprocessing framework, and that you can use for working with and publishing your geospatial data.
* [Docker Desktop](https://www.docker.com/products/docker-desktop/) - software used to create and run instances of the `geoprocessing` container images on the users computer.  For Windows users, it also provides a way to install and run the geoprocessing framework within the Windows Subsystem for Linux (WSL).
* [VS Code](https://code.visualstudio.com/) - provides an integrated development environment (IDE) for managing a geoprocessing project including code editing, command-line terminal, Github integration, and more.
* [Amazon Web Service (AWS)](https://aws.amazon.com/what-is-aws/) - AWS is the cloud service provider that ultimately hosts your geoprocessing project and integrates with a SeaSketch project to run reports on demand.  It provisions the necessary storage, compute and database infrastructure automatically using [CDK](https://aws.amazon.com/cdk/).

# Known Issues

These are important to keep in mind when developing reports:

* If users cannot draw sketches on land, then Rasters must be clipped to land.  This is true for any place within the planning area that the user cannot draw.
* Holes should not be allowed in sketch polygons (such as via shapefile import), unless they are due to preprocessor clipping of non-eez areas like land.

The reason is because Geoblaze doesn’t handle holes in polygons.  When given a polygon for overlap, like geoblaze.sum(raster, polygon) if it finds value within the hole, it will include it in the result (think sum) when it should exclude it.
The right solution is to add support to geoblaze.  In the interim a hack was done in the overlapRaster toolbox function to remove any holes from the sketch GeoJSON just prior to running a geoblaze.sum or geoblaze.histogram.
So if you allow the sketch have holes that should exclude raster value, that will not happen!  The toolbox function will just remove the holes and happily include any raster value that is there.

* When working with VectorDatasources, requesting a union of subdivided eez polygons will occasionally throw a "looping" error - see https://github.com/seasketch/geoprocessing/issues/72 and https://github.com/seasketch/union-subdivided-polygons/issues/5.  It is not recommended to use unionProperty with the EEZ datasource, unless you thoroughly test with the country you are working with.  In practice this is not necessary anyway unless you are working with a complex EEZ boundary.