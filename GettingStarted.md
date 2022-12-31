## Getting Started

The building blocks of using the geoprocessing library include Github, NodeJS, VSCode, Docker Desktop, and Amazon Web Service (AWS).

### MacOS

* Install [Node JS](https://nodejs.org/en/download/) >= v16.0.0
  * [nvm](https://github.com/nvm-sh/nvm) is great for this, then `nvm install v16`.  May require installing XCode developer tool
  * Then open your Terminal app of choice and run `node -v` to check version

### Windows

The geoprocessing library is not tested to run directly in a Windows environment so the best way to develop a geoprocessing project on Windows is to do almost all your work in a Ubuntu Docker container running on top of the Windows Subsystem for Linux (WSL2).  Docker Desktop and VSCode both know how to hook in and work seamlessly with WSL2.

Install the building blocks:
* Install [WSL2 with Ubuntu distribution](https://learn.microsoft.com/en-us/windows/wsl/install)
* Install [Docker Desktop with WSL2 support](https://docs.docker.com/desktop/windows/wsl/) and make sure it's running
* Install [Java runtime](https://stackoverflow.com/questions/63866813/what-is-the-proper-way-of-using-jdk-on-wsl2-on-windows-10) in Ubuntu (required by AWS CDK library)
* Install [Git in Ubuntu and Windows](https://learn.microsoft.com/en-us/windows/wsl/tutorials/wsl-git)
* Install [awscli for Windows](https://docs.aws.amazon.com/cli/latest/userguide/getting-started-install.html) and [link into Ubuntu system](https://stackoverflow.com/questions/52238512/how-to-access-aws-config-file-from-wsl-windows-subsystem-for-linux/53083079#53083079)
* Install [VSCode and setup with WSL2](https://learn.microsoft.com/en-us/windows/wsl/tutorials/wsl-vscode).
* Install [Node JS](https://nodejs.org/en/download/) >= v16.0.0
  * [nvm](https://github.com/nvm-sh/nvm) is great for this, then `nvm install v16`.  May require installing XCode developer tool
  * Then open your Terminal app of choice and run `node -v` to check version
* Install [NPM](https://www.npmjs.com/) package manager >= v8.5.0 after installing node.  The version that comes with node may not be recent enough.
  * `npm --version` to check
  * `npm install -g latest`

Setup git repository and VSCode workspace setup:
* Create a Github repository for your geoprocessing project (e.g. `my-site-reports`) or go to an existing Github repo and copy the url to clone it
* Run `Ubuntu on Windows` to open a Ubuntu shell.
* Decide where you want to put your source code and navigate there, e.g. `mkdir src && cd src`
* Clone your new repository - `git clone [your repository url]`.
  * This is where your git credentials need to be already setup in windows and linked properly.
* `cd [your git project folder]`
* `code .` (start VSCode GUI with this folder as workspace)
* Open a terminal in VSCode with `Ctrl-J`

Now follow the instructions below to create a new project or simply `npm install` if it's an existing project

## Creating a new project

Use the init command to create a new project with the `latest` version published to npm
```sh
npx @seasketch/geoprocessing init
```

To install something other than the `latest` version published to NPM, provide the explicit version.  For example:
```sh
npx @seasketch/geoprocessing@0.15.1-beta.1 init 0.15.1-beta.1
```

This will download the framework, prompt you for project metadata, and then prompt you for which templates you would like to install.  Templates are sets of ready-to-use functions and clients.  You can extend them, install them at a later time, or quickly remove them if unused.  Once initialized, your project is ready to build and deploy.  Even without templates installed you can deploy your project and it will publish a `datasets` bucket ready to start publishing data into.

Each geoprocessing project you create may contain multiple data preparation routines, functions, and  report clients. For the most part it makes sense to create one new geoprocessing project for each SeaSketch project.

## Deploying a project

When you're ready to deploy your first project to the Amazon Cloud you will need to:
* Create an Amazon [AWS account] such that you can login and access the main AWS Console page (https://aws.amazon.com/premiumsupport/knowledge-center/create-and-activate-aws-account/).  You will find there is a fairly generous [free tier](https://aws.amazon.com/free)
* Create an AWS IAM [admin account](https://docs.aws.amazon.com/IAM/latest/UserGuide/getting-started_create-admin-group.html).  This is what you will use to manage projects.
* Install the [AWS CLI](https://docs.aws.amazon.com/cli/latest/userguide/cli-chap-install.html) and [configure](](https://docs.aws.amazon.com/cli/latest/userguide/cli-configure-files.html)) a new or default profile with your admin credentials in your shell environment


## Templates

Templates are bite-sized bundles that can be installed into your project to get you going quickly.  Dependening on their purpose they may include data prep scripts, geoprocessing functions, and report clients.

After creating your project you can add templates at any time by running:
```sh
geoprocessing add:template
```

This will copy template files directly into your project.  If there happens to be a naming collision, for example if you attempt to install a template twice, then you will get an error and the installation will stop.

Available templates include:
* [`gp-area`](packages/gp-area/README.md)
* [`gp-clip-bbox`](packages/gp-clip-bbox/README.md)
* [`gp-clip-ocean`](packages/gp-clip-ocean/README.md)
* [`gp-raster-stats`](packages/gp-raster-stats/README.md)

## Upgrading

When you create a geoprocessing project, it will be pinned to a specific version of the geoprocessing library in package.json.  You can update to the latest by running:

```sh
npm update @seasketch/geoprocessing@latest
```

You should then run `npm test` and `npm build` to see if anything is broken.  As long as this project is below version 1.0 then there could be breaking changes at any time but it should be limited to minor release increments (0.x) and not point releases (0.x.y).  Consults the [CHANGELOG](CHANGELOG.md) for tips on where to look, and what new features you can now take advantage of.

## Configuring your editor

The first version of @seasketch/geoprocessing support *only* Typescript and having an appropriately setup editor is crucial to taking advantage of this system. It is highly recommended you use [VSCode](https://code.visualstudio.com/). Projects are automatically initialized with settings in `.vscode`, and when prompted you should choose to *Install All* extensions for the best development experience.

## Populating the project with example inputs

Before working on any code your first step should be populating the project with example sketches. When added, your unit tests will automatically be run against these shapes and the client authoring environment will show them while working on ui outputs. These examples should be encoded as GeoJSON and can be downloaded from SeaSketch by using the *Export GeoJSON* context menu action.

```
  /examples/
    sketches/ # <-- examples used by geoprocessing functions
    features/ # <-- examples used by preprocessing functions
```

It's easy to generate these examples using SeaSketch, so be sure to make lots of examples that cover all edge cases. Will your function work with both Sketches and Sketch Collections? Then include both types. Maybe even include Sketches outside the project bounds to make sure error conditions are handled appropriately.

## Creating a geoprocessing function

Geoprocessing projects have a number of npm scripts available. Run `npm run create:function`, and choose "Geoprocessing" for the function type. After following the prompts a template function implementation and unit test file will appear under `src/functions`, as well as a new entry in `geoprocessing.json`. Run `npm test` to run these new unit tests against your examples and verify the initialization of the project if you'd like.

To implement the geoprocessing function, modify the template to incoporate new spatial operations or data. The framework expects your function to accept a Sketch or Sketch Collection (GeoJSON will certain required properties), and it can return any json-serializable object. It can be very helpful to implement a Typescript interface definition to help debug your function and aid the development of the report client ui, and the template includes such a definition to start with.

### Preparing data for geoprocessing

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

#### Packaging data with lambda vs serving over the network

For small datasets there's no need to complicate deployment. GeoJSON encodings of these data can be directly imported as a module and the framework will bundle these data into the lambda javascript code using webpack.

```ts
import ports from "../../data/dist/ports.json"; // 12kB
```

When building lambda functions, the system will warn when the bundle size exceeds 500kB and that threshold can be reached very quickly. Exceeding these guidelines may mean increasingly slower cold-starts.  The limit may be closer to multiple megabytes now. Cold starts occur when the AWS Lambda system starts a new Lambda instance rather than reusing one already in memory and ready to go. With even a 30mb file this can take longer than 10 seconds.

The solution for large datasets is to subdivide them into reasonably sized chunks stored in network storage (s3), create an spatial index of bundle locations, and then have Lambda functions load just the subset of the data they need for analysis in a particular region. Geoprocessing function handlers can then use these data services by creating a new `VectorDataSource`.  Instances of `VectorDataSource` can efficienctly fetch files for a bounding box and even cache them for use in requests for nearby regions.

![subdivision process](https://user-images.githubusercontent.com/511063/79161015-a0375e80-7d8f-11ea-87a9-0658777f2f90.jpg)

#### Deploying raster data for use in reports

Most raster datasets will require separate processing and uploading to s3 for use within geoprocessing functions. Rasters should be converted to cloud optimized geotiffs (COGs) that can be retrieved in an efficient manner from cloud storage. Converting a geotif to a COG can be done by using gdal libraries. An example of this process can be [found here](https://github.com/mcclintock-lab/bermuda-next-reports/blob/master/data/prep_bathymetry_raster_data.sh). (NOTE: the raster functionality uses the geoblaze.js library, which does not currently support COGs, so the full raster will be downloaded for processing. Running the COG conversion is still useful, though, for when COGs are fully supported in the code). 

### Running unit tests

When generating geoprocessing function templates using npm scripts, two test files will also be created (e.g. `functions/myFunctionSmoke.test.ts` and `functions/myFunctionUnit.test.ts` ). The smoke tests have 2 objectives: make sure your function exists and write out the results of the runs with the example sketches. The unit tests execute the functions and can be used to test correct output values. All unit tests can be run using `npm test`. This template by default will run your function against all sketches in `examples/sketches` and save the output to `examples/output`, which will be used when debugging the geoprocessing clients. 

Be default, each smoke test will be added to the @smoke group, and unit tests will be added to the @unit group. (Groups are specified in the docstring at the top of the file). To pass flags from npm to jest during tests, separate the npm test command from the jest flags using '--'. For example, to run just the smoke or unit test groups, you can send the --group flag to jest:

```bash
npm test -- --group=smoke #run only the smoke tests in a project
```

You can also run a target test by using the -t option, for example, running just a test called 'areaTest':
```bash
npm test -- -t=areaTest #run target test 'areaTest'
```

### Debugging unit tests

Each project you create includes a debug launcher which is useful for debugging your function.  With the geoprocessing repo checked out and open in VSCode, just add a breakpoint or a `debugger` call in one of your tests or in one of your functions, click the `Debug` menu in the left toolbar (picture of a bug) and select the appropriate package.  The debugger should break at the appropriate place.

#### More resources

  * [Preprocessing functions (TODO:)]()

## Creating a geoprocessing client

Client report UI's are React components that run in iframes within SeaSketch. To generate a new report, run `npm run create:client`. This will create a template under `src/clients/` along with a simple unit test and entry in `geoprocessing.json`. 

The framework uses [Storybook](https://storybook.js.org/) to provide a environment to test your client using the results of your geoprocessing functions run on `examples/sketches`. To start, run `npm run storybook`. Be sure to run `npm test` to generate or update test outputs before using the storybook.

## Deployment

```bash
npm run build # first create lambda and client bundles
AWS_PROFILE=my-profile npm run deploy # deploy using aws credentials
```

After running deploy the service metadata endpoint will be shown. This can be referenced when linking to SeaSketch.

## Integration with SeaSketch

You will need the url shown after deploying the project, or need to retrieve it using `AWS_PROFILE=my-profile npm run url`. This url, along with the name of the report client, can be entered into the Sketch Class admin interface.

![sketch class admin screenshot](https://user-images.githubusercontent.com/511063/79162748-a7ac3700-7d92-11ea-9f30-2272fea15299.png)