Getting Started:

* [Concepts](Concepts)
* [Tutorials](Tutorials)
* [Tips and Tricks](Tipsandtricks)
* [Extending](Extending)
* [Architecture](Architecture)
* [Contributing](Contributing)

* [API Docs](https://seasketch.github.io/geoprocessing/api)
* [UI Component Library](https://seasketch.github.io/geoprocessing/storybook)

# Features

* Cloud-native serverless architecture
* Plug-and-play with SeaSketch platform
* End-to-end support and use of [Typescript](https://www.typescriptlang.org/)
* Project generator and built-in commands for common project tasks
* Library of [React](https://reactjs.org/) UI components ready to add to reports.
* [Docker workspace](https://hub.docker.com/u/seasketch) preloaded with open source geo tools for data preparation.
* Supports extended GeoJSON feature types called Sketches and SketchCollections suited to collaborative spatial planning
* Uses cloud-optimized techniques for storing and retrieving large datasets over a network including [Flatgeobuf](https://flatgeobuf.org/), [Cloud-optimized GeoTIFFs (COGs)](https://www.cogeo.org/), and [subdivision](https://github.com/seasketch/union-subdivided-polygons).
* Toolbox of geoprocessing functions utilizing [Turf JS](http://turfjs.org/), [Geoblaze](https://geoblaze.io/), [Simple Statistics](https://simplestatistics.org/).
* [Templates](#Templates) for common planning use cases that can be installed into your project.
* Cloud-native serverless architecture using [AWS Cloud Formation](https://aws.amazon.com/cloudformation/), with automated provisioning and migration as a project evolves.
* APIs for accessing project resources and integration including REST, Web Socket, and IFrame postMessage.

# 3rd Party Building Blocks

Your computer will interact with a number of building blocks when creating a `geoprocessing` project, many of which are 3rd party software and services. The main building blocks include:

* [Github](https://github.com/seasketch/geoprocessing) - hosts the `geoprocessing` code repository.  It's also the recommended place to host your geoprocessing project.
* [NPM](https://www.npmjs.com/package/@seasketch/geoprocessing) - the Node Package Manager or NPM, hosts the `geoprocessing` Javascript package and allows it to be installed on your computer. It consists of an online repository for hosting Javascript packages, and a client library that is bundled with NodeJS on your local computer.
* [NodeJS](https://nodejs.org/en/) - an open source, cross-platform Javascript environment that allows Javascript code to be run on your computer.  The `geoprocessing` framework is written almost entirely in Typescript, which is converted to Javascript.  Every time you run a geoprocessing command, NodeJS is what is used behind the scenes to execute it.
* [Docker hub](https://hub.docker.com/repository/docker/seasketch) - Docker Hub is a container image registry.  Container images are lightweight, standalone, executable packages of software that include everything needed to be self-sufficient: code, runtime, system tools, system libraries and settings.  Docker Hub publishes the `geoprocessing` docker container images including `geoprocessing-workspace` and `geoprocessing-db`, which together provide a full suite of geospatial software needed by the geoprocessing framework, and that you can use for working with and publishing your geospatial data.
* [Docker Desktop](https://www.docker.com/products/docker-desktop/) - software used to create and run instances of the `geoprocessing` container images on the users computer.  For Windows users, it also provides a way to install and run the geoprocessing framework within the Windows Subsystem for Linux (WSL).
* [VS Code](https://code.visualstudio.com/) - provides an integrated development environment (IDE) for managing a geoprocessing project including code editing, command-line terminal, Github integration, and more.
* [Amazon Web Service (AWS)](https://aws.amazon.com/what-is-aws/) - AWS is the cloud service provider that ultimately hosts your geoprocessing project and integrates with a SeaSketch project to run reports on demand.  It provisions the necessary storage, compute and database infrastructure automatically using [CDK](https://aws.amazon.com/cdk/). 