# Links
* [Getting Started](/GettingStarted.md)
* [API Docs](https://seasketch.github.io/geoprocessing/api)
* [UI Components](https://seasketch.github.io/geoprocessing/storybook)
* [Architecture](/design/architecture.md)
* [Contributing](/Contributing.md)
* [Publishing](/Publishing.md)

## What is this framework for?

This frameworks niche is running spatial analysis, particularly overlay statistics, and generating real-time reports at scale, with different input, such as part of a collaborative spatial planning process.

Often, the original analysis might be prototyped in an environment like R, Jupyter Notebook, ArcGIS, QGIS, etc. and this framework can be used to "operationalize" the analysis at a cost, speed and scale that is hard to match with other products.

## Who is this framework for?

  This framework is specifically targeted to code-savvy folks that want to create and host geoprocessing projects themselves and plug them into their SeaSketch project, though it is not dependent on SeaSketch.  The SeaSketch team uses it for all projects, here are some [public ones](https://github.com/seasketch/geoprocessing/network/dependents?package_id=UGFja2FnZS0xMTc3OTQ1NDg5)

  The primary efficiency to this framework is that almost everything is written in Typescript/Javascript, both backend and frontend.  Third-party tools are accessible via Node bindings (AWS) or a standard shell environment using Docker (OGR, GDAL, PostGIS, Python).

## Goals

* Spins up to meet high demand, then spins down to near zero cost when not in use.
* Plug-and-play with the [SeaSketch](https://seasketch.org) platform
* Make it relatively easy to create, publish and manage a geoprocessing project with data, functions, and reports in the cloud

## Features
* Cloud-optimized techniques for indexing, storing and retrieving from big datasets to power analysis including [Flatgeobuf](https://flatgeobuf.org/), [Cloud-optimized GeoTIFFs (COGs)](https://www.cogeo.org/), and [subdivision](https://github.com/seasketch/union-subdivided-polygons).
* Core library with command-line interface (CLI) for managing geoprocessing projects, and a straightforward upgrade path to new versions.
* [Docker workspace](https://hub.docker.com/u/seasketch) packed with open source tools for scripting data prep workflows.
* Toolbox of geoprocessing functions utilizing [Turf JS](http://turfjs.org/), [Geoblaze](https://geoblaze.io/), [Simple Statistics](https://simplestatistics.org/).
* Library of [React](https://reactjs.org/) components ready to add to report clients.
* [Templates](#Templates) for common planning use cases that can be installed into your project.
* Cloud-native serverless architecture with automated provisioning and migration as a project evolves.
* APIs for accessing project resources and integration including REST, Web Socket, and IFrame postMessage.
