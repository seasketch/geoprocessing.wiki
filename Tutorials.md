The following tutorials walk through creating and managing a `geoprocessing` project from start to finish.  The [fsm-reports](https://github.com/seasketch/fsm-reports) code repository is an example of a fully established project.

# Before You Begin

You will need a computer running at least the following operating system:
* Windows 11
* MacOS 11.6.8 Big Sur
* Linux: it should be possible to run on a recent version of Linux such as Ubuntu, Debian, or Fedora that are capable of running VSCode and Docker Desktop.  However this is untested and undocumented at this time.

Web browser
* Chrome is the most common but Firefox, Safari, Edge can also work.  Their developer tools will all be a little different.

## Skills Required

The tutorials will only walk you through the initial setup of the software. You may want to further customize the reports or run into an issue on your system that you need to work around or fix.  Here are some specific skills that you may need to develop to be successful:
* Installing and running software in your operating system
* [Git and Github](https://www.youtube.com/watch?v=RGOj5yH7evk)
* [Node JS](https://www.freecodecamp.org/news/what-is-node-js/) development
* [VSCode](https://www.youtube.com/watch?v=WPqXP_kLzpo) integrated development environment (IDE)
* [code debugging](https://www.freecodecamp.org/news/what-is-debugging-how-to-debug-code/)
* [bash](https://www.freecodecamp.org/news/linux-command-line-bash-tutorial/) command line
* [react](https://www.freecodecamp.org/learn/front-end-development-libraries/#react) user interface development
* [typescript](https://www.freecodecamp.org/news/programming-in-typescript/) code development

## Architecture

Your computer will interact with a number of building blocks when creating a `geoprocessing` project, many of which are 3rd party software and services. The main building blocks include:
* [Github](https://github.com/seasketch/geoprocessing) - hosts the `geoprocessing` code repository.  It's also the recommended place to host your geoprocessing project.
* [NPM](https://www.npmjs.com/package/@seasketch/geoprocessing) - the Node Package Manager or NPM, hosts the `geoprocessing` Javascript package and allows it to be installed on your computer. It consists of an online repository for hosting Javascript packages, and a client library that is bundled with NodeJS on your local computer.
* [NodeJS](https://nodejs.org/en/) - an open source, cross-platform Javascript environment that allows Javascript code to be run on your computer.  The `geoprocessing` framework is written almost entirely in Typescript, which is converted to Javascript.  Every time you run a geoprocessing command, NodeJS is what is used behind the scenes to execute it.
* [Docker hub](https://hub.docker.com/repository/docker/seasketch) - Docker Hub is a container image registry.  Container images are lightweight, standalone, executable packages of software that include everything needed to be self-sufficient: code, runtime, system tools, system libraries and settings.  Docker Hub publishes the `geoprocessing` docker container images including `geoprocessing-workspace` and `geoprocessing-db`, which together provide a full suite of geospatial software needed by the geoprocessing framework, and that you can use for working with and publishing your geospatial data.
* [Docker Desktop](https://www.docker.com/products/docker-desktop/) - software used to create and run instances of the `geoprocessing` container images on the users computer.  For Windows users, it also provides a way to install and run the geoprocessing framework within the Windows Subsystem for Linux (WSL).
* [VS Code](https://code.visualstudio.com/) - provides an integrated development environment (IDE) for managing a geoprocessing project including code editing, command-line terminal, Github integration, and more.
* [Amazon Web Service (AWS)](https://aws.amazon.com/what-is-aws/) - AWS is the cloud service provider that ultimately hosts your geoprocessing project and integrates with a SeaSketch project to run reports on demand.  It provisions the necessary storage, compute and database infrastructure automatically using [CDK](https://aws.amazon.com/cdk/).

# Initial System Setup

This tutorial sets up your system and gets it ready to create a new `geoprocessing` project or run an existing project..

## MacOS

* Install [Docker Desktop](https://www.docker.com/products/docker-desktop/) for either Apple chip or Intel chip as appropriate to your system and make sure it's running.
  * If you don't know which you have, click the apple icon in the top left and select `About This Mac` and look for `Processor`
* Install [Node JS](https://nodejs.org/en/download/) >= v16.0.0
  * [nvm](https://github.com/nvm-sh/nvm) is great for this, then `nvm install v16`.  May ask you to first install XCode developer tools as well which is available through the App Store or follow the instructions provided when you try to install nvm.
  * Then open your Terminal app of choice and run `node -v` to check your node version
* Install [VS Code](https://code.visualstudio.com)
  * ToDo - Install recommended extensions
* Install [NPM](https://www.npmjs.com/) package manager >= v8.5.0 after installing node.  The version that comes with node may not be recent enough.
  * `npm --version` to check
  * `npm install -g latest`

## Windows

For Windows, your `geoprocessing` project and the underlying code run in a Ubuntu Docker container running on top of the Windows Subsystem for Linux (WSL2).  Docker Desktop and VSCode both know how to work seamlessly with WSL2.

In Windows:
* Install [WSL2 with Ubuntu distribution](https://learn.microsoft.com/en-us/windows/wsl/install)
* Install [Docker Desktop with WSL2 support](https://docs.docker.com/desktop/windows/wsl/) and make sure Docker is running
* Open start menu -> `Ubuntu on Windows`
  * This will start a bash shell in your Ubuntu Linux home directory

In Ubuntu:
* Install [Java runtime](https://stackoverflow.com/questions/63866813/what-is-the-proper-way-of-using-jdk-on-wsl2-on-windows-10) in Ubuntu (required by AWS CDK library)
* Install [Git in Ubuntu and Windows](https://learn.microsoft.com/en-us/windows/wsl/tutorials/wsl-git)
* Install [VS Code](https://learn.microsoft.com/en-us/windows/wsl/tutorials/wsl-vscode) in Windows and setup with WSL2.
  * ToDo - Install recommended extensions
* Install [Node JS](https://nodejs.org/en/download/) >= v16.0.0 in Ubuntu
  * [nvm](https://github.com/nvm-sh/nvm) is great for this, then `nvm install v16`.
  * Then open your Terminal app of choice and run `node -v` to check version
* Install [NPM](https://www.npmjs.com/) package manager >= v8.5.0 after installing node.  The version that comes with node may not be recent enough.
  * `npm --version` to check
  * `npm install -g latest`

At this point your system is ready for you to `create a new project`, or `setup an existing project`

# Creating a New Geoprocessing Project

Windows:
* Open start menu -> `Ubuntu on Windows`
  * This will start a bash shell in your Ubuntu Linux home directory
* Create a directory to put your source code
  * `mkdir -d src`
* Start VSCode in the Ubuntu terminal
  * `code .`
  * This will install a vscode-server package that bridges your Windows and Ubuntu Linux environments so that VSCode will run in Windows and connect with your source code living in your Ubuntu Linux project directory.
* Open a terminal in VSCode with `Ctrl-J` in Windows or by clicking Terminal -> New Terminal.
  * The current directory of the terminal should be your project folder.

MacOS:
* Open Finder -> Applications -> VSCode
* Open a terminal in VSCode with `Command-J` or by clicking Terminal -> New Terminal
* Create a directory to put your source code and change to that directory
  * `mkdir -d src && cd src`

Now we'll create a new project using `geoprocessing init`.
```sh
npx @seasketch/geoprocessing init
```

This command uses `npx`, which comes with `npm` and allows you to execute commands in a package.  In this case it will fetch the `geoprocessing` library from the `npm` repository and run the `geoprocessing init` command to create a new project.

`init` will download the framework, prompt you for project metadata, and then prompt you for which templates you would like to install.

## Project metadata

As an example, assume you are developing reports for the country of `Samoa`.

Project name: `samoa-reports`

`bounding box`
This should be set to the bounding box of the EEZ for the country.  To come up with some rough numbers, use the [coordinate display](https://tools.geofabrik.de/calc/#type=geofabrik_standard&bbox=5.538062,47.236312,15.371071,54.954937&tab=1&proj=EPSG:4326&places=2) tool from GeoFabrik to identify the bounding box of your planning area.  Use the values from the `Osmosis Copy` section for the top, bottom, left, and right values.  You can change these values later after they are written to `src/project/basic.json` in your project directory.

bounding box values for Samoa:
```
bottom: -15.88
top: -10.96
left: -174.52
right: -170.54
```
Name of the country/site/planning area - `Samoa`
Possessive form of this name - `Samoan`
Templates to install - `None`

## Templates

Templates are bite-sized bundles that can be installed into your project to get you going quickly.  Depending on their purpose they may include data prep scripts, geoprocessing functions, and report clients.

Choose the templates you would like to install during `init` or you can add them later at any time by running:
```sh
geoprocessing add:template
```

This will copy template files directly into your project.  If there happens to be a naming collision, for example if you attempt to install a template twice, then you will get an error and the installation will stop.

Available templates include:
* [`gp-area`](packages/gp-area/README.md)
* [`gp-clip-bbox`](packages/gp-clip-bbox/README.md)
* [`gp-clip-ocean`](packages/gp-clip-ocean/README.md)
* [`gp-raster-stats`](packages/gp-raster-stats/README.md)

## Reopen VSCode in your new workspace

VSCode will have much more features if you establish your new project directory as its workspace.

`Command-O` on MacOS or `Ctrl-O` on Windows or just click `File`->`Open` and select your new project under `[your_username]/src/samoa-reports`

VSCode will re-open and you should see all your project files in the left hand file navigator.
* `Command-J` (MacOS) or `Ctrl-J` (Windows) to reopen your terminal.  Make this a habit to have open at the bottom.

ToDo:
* Explore project config (default datasources, metrics, objective)

## Commit Initial Code To Github

Before we go any further, let's establish a safe place to keep your code.

[Create a new Github repository](https://github.com/new) called `samoa-reports` (change to your own name as appropriate)
  * Do not initialize this repository with any files like a README

In your VSCode terminal, make sure you are in your projects top-level directory.  A shorthand way to do this is `cd ~/src/samoa-reports`.  Now enter the following commands to establish your project as a git repository, connect it to your Github repository you created as a remote called "origin", and finally push your code up to origin.
```
git init
git add .
git commit -m "first commit"
git branch -M main
git remote add origin https://github.com/PUT_YOUR_GITHUB_ORG_OR_USERNAME_HERE/samoa-reports.git
git push -u origin main
```

It may ask you if it can use the Github extension to sign you in using Github.  It will open a browser tab and communicate with the Github website.  If you are already logged in there, then it should be done quickly, otherwise it may have you log-in to Github.

You should eventually see your code commit proceed in the VSCode terminal.  You can then browse to your Github repository and see that your first commit is present at https://github.com/[YOUR_GITHUB_ORG_OR_USERNAME]/foo-reports

After this point, you can continue using git commands right in the terminal to stage code changes and commit them, or you can use VSCode's [built-in git support](https://code.visualstudio.com/docs/sourcecontrol/overview).

# Preparing Data For Geoprocessing

Data is typically maintained on your local system, outside of the project repository, and then linked in as the `project/data/src` folder.

Assuming you are in a terminal in your project folder:
```
ln -s /path/to/my/data data/src
```

Implementing geoprocessing for vector data typically will involve data encoded as GeoJSON for use with libraries such as [turf](https://turfjs.org/) and [martinez-polygon-clipping](https://github.com/w8r/martinez). The efficiency of functions is largely determined by how these data are represented. Here are a few important points to keep in mind when preparing data:

  * Lambda functions are limited to 3gb of memory, max
  * Lambda "cold-starts" will start to slow with bundle sizes > 1-2 MB
  * A decimal precision of 6 digits in GeoJSON represents 10 cm of resolution (Anything higher is a waste, but by default most datasets are wasteful)
  * A large driver of size in many datasets is often the complex shoreline, which may be simplified without harm in some cases.

Projects start with a location under `data/` designed to facilitate workflows to turn raw data into efficient encodings for use with lambda functions. It includes a Dockerfile and docker-compose setup with a PostGIS database and OGR/GDAL tools that can run data prep tasks without dependence on the configuration of the author's desktop machine. More details on this setup can be found in the [data/README.md](https://github.com/seasketch/geoprocessing/blob/master/packages/geoprocessing/templates/project/data/README.md) file.

## Packaging data with lambda vs serving over the network

For small datasets there's no need to complicate deployment. GeoJSON encodings of these data can be directly imported as a module and the framework will bundle these data into the lambda javascript code using webpack.

```ts
import ports from "../../data/dist/ports.json"; // 12kB
```

When building lambda functions, the system will warn when the bundle size exceeds 500kB and that threshold can be reached very quickly. Exceeding these guidelines may mean increasingly slower cold-starts.  The limit may be closer to multiple megabytes now. Cold starts occur when the AWS Lambda system starts a new Lambda instance rather than reusing one already in memory and ready to go. With even a 30mb file this can take longer than 10 seconds.

The solution for large datasets is to subdivide them into reasonably sized chunks stored in network storage (s3), create an spatial index of bundle locations, and then have Lambda functions load just the subset of the data they need for analysis in a particular region. Geoprocessing function handlers can then use these data services by creating a new `VectorDataSource`.  Instances of `VectorDataSource` can efficienctly fetch files for a bounding box and even cache them for use in requests for nearby regions.

![subdivision process](https://user-images.githubusercontent.com/511063/79161015-a0375e80-7d8f-11ea-87a9-0658777f2f90.jpg)

# Importing a Datasource

# Publishing a Datasource

# Creating A Preprocessing Function

ToDo: using global eez and land datasources

# Creating A Geoprocessing Function

Geoprocessing projects have a number of npm scripts available. Run `npm run create:function`, and choose "Geoprocessing" for the function type. After following the prompts a template function implementation and unit test file will appear under `src/functions`, as well as a new entry in `geoprocessing.json`. Run `npm test` to run these new unit tests against your examples and verify the initialization of the project if you'd like.

To implement the geoprocessing function, modify the template to incoporate new spatial operations or data. The framework expects your function to accept a Sketch or Sketch Collection (GeoJSON will certain required properties), and it can return any json-serializable object. It can be very helpful to implement a Typescript interface definition to help debug your function and aid the development of the report client ui, and the template includes such a definition to start with.

# Running unit tests

When generating geoprocessing function templates using npm scripts, two test files will also be created (e.g. `functions/myFunctionSmoke.test.ts` and `functions/myFunctionUnit.test.ts` ). The smoke tests have 2 objectives: make sure your function exists and write out the results of the runs with the example sketches. The unit tests execute the functions and can be used to test correct output values. All unit tests can be run using `npm test`. This template by default will run your function against all sketches in `examples/sketches` and save the output to `examples/output`, which will be used when debugging the geoprocessing clients. 

Be default, each smoke test will be added to the @smoke group, and unit tests will be added to the @unit group. (Groups are specified in the docstring at the top of the file). To pass flags from npm to jest during tests, separate the npm test command from the jest flags using '--'. For example, to run just the smoke or unit test groups, you can send the --group flag to jest:

```bash
npm test -- --group=smoke #run only the smoke tests in a project
```

You can also run a target test by using the -t option, for example, running just a test called 'areaTest':
```bash
npm test -- -t=areaTest #run target test 'areaTest'
```

# Debugging unit tests

Each project you create includes a debug launcher which is useful for debugging your function.  With the geoprocessing repo checked out and open in VSCode, just add a breakpoint or a `debugger` call in one of your tests or in one of your functions, click the `Debug` menu in the left toolbar (picture of a bug) and select the appropriate package.  The debugger should break at the appropriate place.

# Creating a geoprocessing client

Client report UI's are React components that run in iframes within SeaSketch. To generate a new report, run `npm run create:client`. This will create a template under `src/clients/` along with a simple unit test and entry in `geoprocessing.json`. 

The framework uses [Storybook](https://storybook.js.org/) to provide a environment to test your client using the results of your geoprocessing functions run on `examples/sketches`. To start, run `npm run storybook`. Be sure to run `npm test` to generate or update test outputs before using the storybook.

# Cloud Setup

This isn't needed until you are ready to deploy your project on Amazon's servers and integrate it with a SeaSketch project.

* Create an Amazon [AWS account] such that you can login and access the main AWS Console page (https://aws.amazon.com/premiumsupport/knowledge-center/create-and-activate-aws-account/).  You will find there is a fairly generous [free tier](https://aws.amazon.com/free)
* Create an AWS IAM [admin account](https://docs.aws.amazon.com/IAM/latest/UserGuide/getting-started_create-admin-group.html).  This is what you will use to manage projects.

## MacOS
* Install the [AWS CLI](https://docs.aws.amazon.com/cli/latest/userguide/cli-chap-install.html) and [configure](https://docs.aws.amazon.com/cli/latest/userguide/cli-configure-files.html) it with your IAM account credentials.

## Windows
* Install [awscli for Windows](https://docs.aws.amazon.com/cli/latest/userguide/getting-started-install.html). This should establish a new or default AWS profile with admin credentials and configure it for use with your Windows shell environment.  You will then link [into Ubuntu system](https://stackoverflow.com/questions/52238512/how-to-access-aws-config-file-from-wsl-windows-subsystem-for-linux/53083079#53083079)

# Deployment

```bash
npm run build
npm run deploy
```

After running deploy the service metadata endpoint will be shown. This can be referenced when linking to SeaSketch.

# Integration with SeaSketch

You will need the url shown after deploying the project, or need to retrieve it using `AWS_PROFILE=my-profile npm run url`. This url, along with the name of the report client, can be entered into the Sketch Class admin interface.

![sketch class admin screenshot](https://user-images.githubusercontent.com/511063/79162748-a7ac3700-7d92-11ea-9f30-2272fea15299.png)

# Populating the project with SeaSketch example inputs

Before working on any code your first step should be populating the project with example sketches. When added, your unit tests will automatically be run against these shapes and the client authoring environment will show them while working on ui outputs. These examples should be encoded as GeoJSON and can be downloaded from SeaSketch by using the *Export GeoJSON* context menu action.

```
  /examples/
    sketches/ # <-- examples used by geoprocessing functions
    features/ # <-- examples used by preprocessing functions
```

It's easy to generate these examples using SeaSketch, so be sure to make lots of examples that cover all edge cases. Will your function work with both Sketches and Sketch Collections? Then include both types. Maybe even include Sketches outside the project bounds to make sure error conditions are handled appropriately.

# Upgrading

When you create a geoprocessing project, it will be pinned to a specific version of the geoprocessing library in package.json.  You can update to the latest by running:

```sh
npm update @seasketch/geoprocessing@latest
```

You should then run `npm test` and `npm build` to see if anything is broken.  As long as this project is below version 1.0 then there could be breaking changes at any time but it should be limited to minor release increments (0.x) and not point releases (0.x.y).  Consults the [CHANGELOG](CHANGELOG.md) for tips on where to look, and what new features you can now take advantage of.