These tutorials will teach you how to create, deploy and manage a `geoprocessing` project.  But there is a limit to what they teach and there is a limit to what this framework does out of the box.

At some point you may need to extend the framework to meet your needs, build new functions and UI components, or run into issues with your specific computer system, and you will need have additional skills to overcome that. Here is a short list of resources to help you:

* [Git and Github](https://www.youtube.com/watch?v=RGOj5yH7evk)
* [Node JS](https://www.freecodecamp.org/news/what-is-node-js/) development
* [VSCode](https://www.youtube.com/watch?v=WPqXP_kLzpo) integrated development environment (IDE)
* [Code debugging](https://www.freecodecamp.org/news/what-is-debugging-how-to-debug-code/)
* [Bash](https://www.freecodecamp.org/news/linux-command-line-bash-tutorial/) command line
* [React](https://www.freecodecamp.org/learn/front-end-development-libraries/#react) user interface development
* [Typescript](https://www.freecodecamp.org/news/programming-in-typescript/) code development
* [QGIS](https://www.qgis.org/en/site/) and [tutorials](https://www.qgistutorials.com/en/)
* [GDAL](https://gdal.org/index.html) and [tutorials](https://gdal.org/tutorials/index.html)

# Tutorial List

* [Initial system setup](#initial-system-setup)
* [Create a new geoprocessing project](#create-a-new-geoprocessing-project)
* [Link project data](#link-project-data)
* [Import datasource](#import-datasource)
* [First build and deploy](#first-build-and-deploy)
* [Publish a datasource](#publish-a-datasource)
* [Create SeaSketch project and generate test sketches](#create-seasketch-project-and-generate-test-sketches)
* [Create a preprocessing function](#create-a-preprocessing-function)
* [Create a geoprocessing function](#create-a-geoprocessing-function)
* [Create a report UI client](#create-a-report-ui-client)
* [Integration with SeaSketch](#integration-with-seasketch)
* [Setup an existing geoprocessing project](#setup-an-exising-geoprocessing-project)

# Assumptions

Unless otherwise instructed:

* You are working within VSCode, with your top-level directory open as the project workspace
* All commands are entered within a VSCode terminal, usually with the top-level project directory as the current working directory

# Initial System Setup

This tutorial gets your system ready to [create a new geoprocessing project](#create-a-new-geoprocessing-project) or [setup an existing project](#setup-an-exising-geoprocessing-project).

Examples of existing projects for reference and inspiration:

* [FSM Reports](https://github.com/seasketch/fsm-reports)
* [Samoa Reports](https://github.com/seasketch/samoa-reports)

You will need a computer running at least:

* Windows 11
* MacOS 11.6.8 Big Sur
* Linux: untested but recent versions of Linux such as Ubuntu, Debian, or Fedora should be possible that are capable of running VSCode and Docker Desktop.

Web browser

* Chrome is the most common but Firefox, Safari, Edge can also work.  Their developer tools will all be a little different.

## MacOS

* Install [Docker Desktop](https://www.docker.com/products/docker-desktop/) for either Apple chip or Intel chip as appropriate to your system and make sure it's running.
  * If you don't know which you have, click the apple icon in the top left and select `About This Mac` and look for `Processor`
* Install [Node JS](https://nodejs.org/en/download/) >= v16.0.0
  * [nvm](https://github.com/nvm-sh/nvm) is great for this, then `nvm install v16`.  May ask you to first install XCode developer tools as well which is available through the App Store or follow the instructions provided when you try to install nvm.
  * Then open your Terminal app of choice and run `node -v` to check your node version
* Install [VS Code](https://code.visualstudio.com)
  * Install recommended [extensions](https://code.visualstudio.com/docs/editor/extension-marketplace) when prompted.  If not prompted, go to the `Extensions` panel on the left side and install the extensions named in [this file](https://github.com/seasketch/geoprocessing/blob/dev/packages/geoprocessing/templates/project/.vscode/extensions.json)

* Install [NPM](https://www.npmjs.com/) package manager >= v8.5.0 after installing node.  The version that comes with node may not be recent enough.
  * `npm --version` to check
  * `npm install -g latest`

## Windows

For Windows, your `geoprocessing` project and the underlying code run in a Docker container running Ubuntu Linux.  This is done using the Windows Subsystem for Linux (WSL2).  Docker Desktop and VSCode both know how to work seamlessly with WSL2.  Some of the building blocks you will install in Windows (Git, AWSCLI) and link them into the Ubuntu Docker container.  The rest will be installed directly in the Ubuntu Docker container.

In Windows:

* Install [WSL2 with Ubuntu distribution](https://learn.microsoft.com/en-us/windows/wsl/install)
* Install [Docker Desktop with WSL2 support](https://docs.docker.com/desktop/windows/wsl/) and make sure Docker is running
* Open start menu -> `Ubuntu on Windows`
  * This will start a bash shell in your Ubuntu Linux home directory

In Ubuntu:

* Install [Java runtime](https://stackoverflow.com/questions/63866813/what-is-the-proper-way-of-using-jdk-on-wsl2-on-windows-10) in Ubuntu (required by AWS CDK library)
* Install [Git in Ubuntu and Windows](https://learn.microsoft.com/en-us/windows/wsl/tutorials/wsl-git)
* Install [VS Code](https://learn.microsoft.com/en-us/windows/wsl/tutorials/wsl-vscode) in Windows and setup with WSL2.
  * Install recommended [extensions](https://code.visualstudio.com/docs/editor/extension-marketplace) when prompted.  If not prompted, go to the `Extensions` panel on the left side and install the extensions named in [this file](https://github.com/seasketch/geoprocessing/blob/dev/packages/geoprocessing/templates/project/.vscode/extensions.json)
* Install [Node JS](https://nodejs.org/en/download/) >= v16.0.0 in Ubuntu
  * [nvm](https://github.com/nvm-sh/nvm) is great for this, then `nvm install v16`.
  * Then open your Terminal app of choice and run `node -v` to check version
* Install [NPM](https://www.npmjs.com/) package manager >= v8.5.0 after installing node.  The version that comes with node may not be recent enough.
  * `npm --version` to check
  * `npm install -g latest`

At this point your system is ready for you to `create a new project`, or `setup an existing project`

# Create a New Geoprocessing Project

Assuming [initial system setup](#initial-system-setup) is complete.

First, establish a safe place to keep your code.  [Create a new Github repository](https://github.com/new) called `fsm-reports-test` (change to your own name as appropriate). When creating, do not initialize this repository with any files like a README.

This tutorial now walks through generating a new geoprocessing project codebase and committing it to Github.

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

`init` will download the framework, and then collect project metadata from you by asking questions.

## Project metadata

As an example, assume you are developing reports for the country of `The Federated States of Micronesia`.

```text
? Choose a name for your project fsm-report-test
? Please provide a short description of this project Test drive
```

Now paste the URL of the github repository you created in the first step

```text
? Source code repository location https://github.com/[YOUR_USERNAME_OR_ORG]/fsm-reports-test
```

Now provide your user information that establishes you as the author

```text
? Your name Alex
? Your email alex@gmail.com
? Organization name (optional) 
```

Choose an open source license.  A license is not required.  Skipping will default it to being closed source "All rights reserved"

```text
? Choose a license. MIT
```

Choose an AWS region you would like to deploy the project. The most common is to choose `us-west-1` or `us-east-1`, the US coast closes to the project location.  In some circumstances it can make sense to choose locations in Europe, Asia, Australia, etc. but in practice it's usually not necessary.

```text
? What AWS region would you like to deploy functions in? us-west-1
```

Now enter the bounding box extent of your projects planning area.  For marine planning projects this is typically the extent of the EEZ.

If you have an EEZ polygon boundary dataset, you can lookup the extent in QGIS. Or, to come up with some rough numbers, use the [coordinate display](https://tools.geofabrik.de/calc/#type=geofabrik_standard&bbox=5.538062,47.236312,15.371071,54.954937&tab=1&proj=EPSG:4326&places=2) tool from GeoFabrik to identify the bounding box of your planning area.  Use the values from the `Osmosis Copy` section for the top, bottom, left, and right values.  You can change these values later after they are written to `src/project/basic.json` in your project directory.

```text
? What is the projects minimum latitude in degrees (bottom)? (-180.0 to 180.0) -1.174
? What is the projects maximum latitude in degrees (top)? (-180.0 to 180.0) 13.45
? What is the projects minimum longitude in degrees (left)? (-180.0 to 180.0) 135.31
? What is the projects minimum longitude in degrees (right)? (-180.0 to 180.0) 165.68
```

The answers to the next questions provide useful nouns for use in report display

```text
? What is the name of the country/site/planning area? (e.g. Samoa) Micronesia
? Is there a possessive form of this name? (e.g. Samoan) Leave blank if not Micronesian
```

Finally, there are templates available that provide functions and reports for specific use cases.  Currently, these templates are out of date and need an update.  You can skip them.  Stay tuned for more there.

```text
? What templates would you like to install? (you can always add them later) 
```

Once complete your project will have been created in your home directory, `~/src/fsm-reports`.

# Project Structure

## Configuration Files

Most of these files you can hand edit, with some noted exceptions.

* `package.json` - Javascript [package](https://docs.npmjs.com/cli/v9/configuring-npm/package-json) configuration that defines things like the project name, author, and third-party dependencies.  The [npm](https://docs.npmjs.com/cli/v6/commands) command is typically used to add, upgrade, or remove dependencies using `npm install`, otherwise it can be hand-edited.
* `geoprocessing.json` - file used to register assets to be bundled for deployment.  If they aren't registered here, then they won't be included in the bundle.
* `tsconfig.json` - contains configuration for the [Typescript](https://www.typescriptlang.org/docs/handbook/tsconfig-json.html) compiler
* `project/` - contains project configuration files.  
  * `basic.json` - contains basic project configuration.
    * bbox - the bounding box of the project as [bottom, top, left, right]
    * noun - the name of the planning region (e.g. Micronesia)
    * nounPossessive - the name of the planning region as a form of membership (e.g. Micronesian)
  * `datasources.json` - contains an array of one or more registered datasources, which can be global (url) or local (file path), with a format of vector or raster or subdivided.  Global datasources can be manually added/edited in this file, but local datasources should use the [import](#import-datasource) process.
  * `metrics.json` - contains an array of one or more metric groups.  Each group defines a metric to calculate, with one or more data classes, derived from one or more datasources, measuring progress towards a planning objective.  An initial boundaryAreaOverlap metric group is included in the file by default that uses the global eez datasource.
  * `objectives.json` - contains an array of one or more objectives for your planning process.  A default objective is included for protection of `20%` of the EEZ.

The JSON objects in these files all follow a strict structure (schema) that must be maintained or you will get validation errors when running commands.

* [Basic](https://github.com/seasketch/geoprocessing/blob/dev/packages/geoprocessing/src/types/projectBasic.ts)
* [Datasources](https://github.com/seasketch/geoprocessing/blob/dev/packages/geoprocessing/src/types/datasource.ts)
* [MetricGroup](https://github.com/seasketch/geoprocessing/blob/dev/packages/geoprocessing/src/types/metricGroup.ts)
  * [DataClass](https://github.com/seasketch/geoprocessing/blob/dev/packages/geoprocessing/src/types/dataclass.ts)
* [Objective](https://github.com/seasketch/geoprocessing/blob/dev/packages/geoprocessing/src/types/objective.ts)

## Project Assets

* `src/` - contains all source code
  * `clients/` - UI clients defining report pages
  * `components/` - UI building blocks of a report page
  * `functions/` - contains preprocessor and geoprocessor functions that take input and return output.  Get bundled into AWS Lambda functions and run on-demand.

A [ProjectClient](https://seasketch.github.io/geoprocessing/api/classes/geoprocessing.ProjectClientBase.html) class is available in `project/projectClients.ts` that, on import by your code, validates and provides quick access to all project configuration including methods that ease working with them.  It is often the first thing you'll see in functions and UI clients and is the bridge that connects your configuration with your code.

### Other

* `node_modules` - contains all of the third-party dependencies added with `npm install`
* `README.md` - default readme file that becomes the published front page of your repo on github.com.  Edit this with information to help your users understand your project.  It could include information or sources on metric calculations and more.
* `package-lock.json` - contains [cached metadata](https://docs.npmjs.com/cli/v9/configuring-npm/package-lock-json) on the 3rd party modules you have installed.  Updates to this file are made automatically and you should commit the changes to your repository at the same time as changes to your package.json.
* `.nvmrc` - a lesser used config file that works with nvm to define the node version to use for this project.  If you use nvm to manage your node version as suggested then you can run `nvm use` in your project and it will install and switch to this version of node.

## Templates

Templates are bite-sized bundles that can be installed into your project to get you going quickly.  Depending on their purpose they may include data prep scripts, geoprocessing functions, and report clients.

Choose the templates you would like to install during `init` or you can add them later at any time by running:

```bash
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

Type `Command-O` on MacOS or `Ctrl-O` on Windows or just click `File`->`Open` and select your new project under `[your_username]/src/fsm-reports-test`

VSCode will re-open and you should see all your project files in the left hand file navigator.

* `Command-J` (MacOS) or `Ctrl-J` (Windows) to reopen your terminal.  Make this a habit to have open.

ToDo: add exploration of project directory config files - default datasources, metrics, objectives

## Commit Initial Code To Github

In your VSCode terminal, make sure you are in your projects top-level directory.  A shorthand way to do this is `cd ~/src/fsm-reports-test`.  Now enter the following commands to establish your project as a git repository, connect it to your Github repository you created as a remote called "origin", and finally push your code up to origin.

```bash
git init
git add .
git commit -m "first commit"
git branch -M main
git remote add origin https://github.com/PUT_YOUR_GITHUB_ORG_OR_USERNAME_HERE/fsm-reports-test.git
git push -u origin main
```

It may ask you if it can use the Github extension to sign you in using Github.  It will open a browser tab and communicate with the Github website.  If you are already logged in there, then it should be done quickly, otherwise it may have you log-in to Github.

You should eventually see your code commit proceed in the VSCode terminal.  You can then browse to your Github repository and see that your first commit is present at https://github.com/[YOUR_GITHUB_ORG_OR_USERNAME]/foo-reports

After this point, you can continue using git commands right in the terminal to stage code changes and commit them, or you can use VSCode's [built-in git support](https://code.visualstudio.com/docs/sourcecontrol/overview).

# Link Project Data

Sample project data for Micronesia is available for [download](https://github.com/seasketch/geoprocessing/files/10560856/FSM_MSP_Data_Example_v1.zip) along with a QGIS project file for data viewing in desktop GIS.

In order to `import` and `publish` local project data to the cloud, it will need to be accessible on your local computer. There are multiple ways to do this, choose the appropriate one for you.

## Option 1. Keep your data where it is

Nothing to do, you will keep your data where it is on your local computer, and provide a direct path to this location on import.

Pros:

* Simple.  Can start with this and progress to more elaborate strategies
* Keeps your data separate from your code
* Can import data from different parts of your filesystem

Cons:

* Can make it hard to collaborate with others because they'll have to match your file structure, which may not be possible for some reason.

## Option 2. Keep your data in your project repository

Copy your datasources directly into the `fsm-reports-test/data/src` directory.

Pros:

* Data and relative import paths are consistent between collaborators
* Data can be kept under version control along with your code.  Just check out and it's ready to go.

Cons:

* You have an additional copy of your data to maintain.  You may not have a way to tell if your data is out of data or not from the source of truth.
* The github repository can get big fast if you have or produce large datasets.
* If your data should not be shared publicly, then the code repo will need to be kept private, which works against the idea of transparent and open science.
* If any file is larger than 100MB it will require use of [Git LFS](https://docs.github.com/en/repositories/working-with-files/managing-large-files/about-large-files-on-github)
  * Maximum of 5gb file size

MacOS this could be as easy as:

```bash
cp -r /my/project/data data/src
```

Windows, you can copy files from your Windows C drive into Ubuntu Linux using the following:

```bash
cp -r /mnt/c/my_project_data data/src
```

Change the `.gitignore` file to allow you to commit your data/src and data/dist directory to Git.  Remove the following lines:

```bash
data/src/**
data/dist/**
```

It's up to you to not make sensitive data public.  By choosing this option, you are possibly committing to it always being private and under managed access control.

## Option 3. Link Data

A symbolic link, is a file that points to another directory on your system.  What you can do is create a symbolic link at `data/src` that points to the top-level directory where you data is maintained elsewhere on your system.

Pros:

* Keeps your data separate from your code but accessed in a consistent way through the `data/src` path.
* Works with cloud-based drive share products like Box and Google Drive which can be your centralized source of truth.

Cons:

* Symbolic links can be a little harder to understand and manage, but are well documented.
* People managing the source of truth that is linked to may update or remove the data, or change the file structure and not tell you.  Running `reimport` scripts will fail and `datasources.json` paths will need to be updated to the correct place.

Steps:

* First, if you use a Cloud Drive product to share and sync data files, make sure your data is synced and you know the path to access it.  See [access Cloud Drive folder](Tipsandtricks#access-cloud-drive-folder)
* Assuming you are using MacOS and your username is `alex`, your path would be `/Users/alex/Library/CloudStorage/Box-Box`

To create the symbolic link, open a terminal and make sure you are in the top-level directory of your geoprocessing project:

```bash
ln -s /Users/alex/Library/CloudStorage/Box-Box data/src
```

Confirm that the symbolic link is in place, points back to your data, and you can see your data files

```bash
ls -al data
ls -al data/src
```

If you put your link in the wrong folder or pointed it to the wrong place, you can always just `rm data/src` to remove it, then start over.  It will only remove the symbolic link and not the data it points to.

## In Summary

None of these options solve the need for collaborators to manage data carefully, to communicate changes, and to ensure that updates are carried all the way through the data pipeline in a coordinated fashion.  The data won't keep itself in sync.

For all of these options, you can tell if your data is out of sync:

* `data/src` is out of date if the `Date modified` timestamp for a file is older than the timestamp for the same file wherever you source and copy your data from.
* `data/dist` is out of date with `data/src` if the `Date modified` timestampe for a file is older than the timestamp for the same file in `data/src`.

# Import datasource

The framework supports import of both vector and raster datasources and this tutorial assumes you have datasets that you want to import, accessible in the `data/src` directory, because you have [linked your project data](#link-project-data).

## Import vector datasource

Vector datasets can be any format supported by [GDAL](https://gdal.org/drivers/vector/index.html) "out of the box".  Common formats include:

* GeoJSON
* GeoPackage
* Shapefile
* File Geodatabase

Importing a vector dataset into your project will:

* Reproject the dataset to the WGS84 spherical coordinate system, aka EPSG:4326.
* Transform the dataset into one or more formats including the [flatgeobuf](https://flatgeobuf.org/) cloud-optimized format and GeoJSON
* Strip out any unnecessary feature properties (to reduce file size)
* Optionally, expand multi-part geometries into single part
* Calculates overall statistics including total area, and area by group property
* Output the result to the `data/dist` directory, ready for testing
* Add datasource to `project/datasource.json`
* Optionally, publish the datasource.

Start the import process and it will ask you a series of questions, press Enter after each one, and look to see if a default answer is provided that is sufficient:

```bash
npm run import:data
? Type of data? Vector
```

Assuming you are using the [FSM example data](#link-project-data) package and it is accessible via the `data/src` directory (using [data link option 2 or 3](#link-project-data)).  Let's import the `eez` boundary from the vector geopackage.

```bash
? Enter path to src file (with filename) data/src/current-vector.gpkg
```

Choose a datasource name that is different than any other datasourceId in `projects/datasources.json`.  The command won't let you press enter if it's a duplicate.

```bash
? Choose unique datasource name (use letters,numbers, -, _ to ensure will work) eez
```

A layer name must be specified if the datasource can store multiple layers.  If your dataset can only store one datasource such as a shapefile or a GeoJSON file, then the layer name should just be the name of the file (minus the extension).  You can use the QGIS project file in the example data to view the available layers in the geopackage.

```bash
? Enter layer name, defaults to filename (eez_mr_osm)
```

If your dataset contains one or more properties that classify the vector features into one or more categories, and you want to report on those categories in your reports, then you can enter those properties now as a comma-separated list.  For example a coral reef dataset containing a `type` propertie that identifies the type of coral present in each polygon. In the case of our EEZ dataset, there are no properties like this so this question is left blank.

```bash
? Enter feature property names that you want to group metrics by (
separated by a comma e.g. prop1,prop2,prop3)
```

By default, all extraneous properties will be removed from your vector dataset on import in order to make it as small as possible.  Any additional properties that you want to keep in should be specified in this next question.  If there are none, just leave it blank.

```bash
? Enter additional feature property names to keep in final datasource (separated by a comma e.g. prop1,prop2,prop3). All others will be filtered out
```

Typically you only need to published Flatgeobuf data, which is cloud-optimized so that geoprocessing functions can fetch features for just the window of data they need (such as the bounding box of a sketch).  But GeoJSON is also available if you want to be able to import data directly in your geoprocessing function typescript files, or inspect the data using a human readable format.  Just scroll with the arrow keys and press the spacebar for each format you want to publish. Flatgeobuf is selected by default and geojson is not so just press enter if you are happy with the default.

```bash
? What formats would you like to publish?  Suggested formats 
already selected (Press <space> to select, <a> to toggle all, <i> 
to invert selection)
❯◉ fgb - FlatGeobuf
 ◯ json - GeoJSON
```

You can import and then publish your data to AWS all in one step, but typically I default to `No` here so that I can ensure it's imported properly and the `keyStats` are properly calculated.  If you answer yes, you must have already done your first deploy of the project, or else the `datasets` bucket won't exist.  You will also need to have your `awscli` setup properly IAM user account credentials.

```bash
? Do you want to publish the datasource to S3 cloud storage? (Use 
arrow keys)
  Yes 
❯ No
```

At this point the import will proceed and various log output will be generated.  Once complete you will find:

* The output file `data/dist/eez.fgb` and possibly `eez.json` if you chose to generate it.
* An updated `project/datasources.json` file with a new entry at the bottom with a datasourceId of `eez`
* Also in this datasource object will be `keyStats` with a total feature `count` of 1 and a total `area` of ~3 trillion square meters.

If the import fails, try again double checking everything.  It is most likely one of the following:

* You aren't running Docker Desktop (required for running GDAL commands)
* You provided a source file path that doesn't point to a valid dataset
* You aren't using a file format supported by GDAL
* The layer name or property names you entered are invalid

## Import raster datasource

Raster datasets can be any format supported by [GDAL](https://gdal.org/drivers/raster/index.html) "out of the box".  Common formats include:

* GeoTIFF

Importing a raster dataset into your project will:

* Reproject the data to the WGS84 spherical coordinate system, aka EPSG:4326.
* Extract a single band of data
* Transform the raster into a [cloud-optimized GeoTIFF](https://www.cogeo.org/)
* Calculates overall statistics including total count and if categorical raster, a count per category
* Output the result to the `data/dist` directory, ready for testing
* Add datasource to `project/datasource.json`
* Optionally, publish the datasource.

Start the import process and it will ask you a series of questions, press Enter after each one, and look to see if a default answer is provided that is sufficient:

```bash
npm run import:data
? Type of data? Raster
```

Assuming you are using the [FSM example data](#link-project-data) package and it is accessible via the `data/src` directory (using [data link option 2 or 3](#link-project-data)).  Let's import the `yesson_octocorals` raster which is a `binary` raster containing cells with value 1 where octocorals are predicted to be present, and value 0 otherwise.

```bash
? Enter path to src file (with filename) data/src/current-raster/offshore/inputs/features/yesson_octocorals.tif
```

Choose a datasource name that is different than any other datasourceId in `projects/datasources.json`.  The command won't let you press enter if it's a duplicate.

```bash
? Choose unique datasource name (use letters, numbers, -, _ to ensure will work) octocorals
```

If the raster has more than one band of data, choose the band you want to extract.  Defaults to band 1, which is what you want if there is only one band anyway.

```bash
? Enter band number to import, defaults to 1
```

Choose what the raster data represents
`Quantitative` - measures one thing.  This could be a binary 0 or 1 value thatidentifies the presence or absence of something, or a value that varies over the geographic surface such as temperature.
`Categorical` - measures presence/absence of multiple groups.  The value of each cell in the band is a numeric group identifier, and thus each cell can represent one and only one group at a time.

```bash
❯ Quantitative - values represent amounts, measurement of single thing
  Categorical - values represent groups
```

Choose a data format to publish.  The one and only raster data format supported is a cloud-optimized GeoTIFF so press Enter and accept the default value here.

```bash
? What formats would you like publish?  Suggested formats already selected
❯◉ tif - Cloud Optimized GeoTiff
```

Raster formats often support a `nodata` value, which is a value that if assigned to a cell, should not be counted as data.  In the case of the octocorals raster, the nodata value is a very very small negative number.  The `+38' portion of this number is a shorthand way of saying add 38 zeros to the end.  In the future this value can be automatically read and used, but for now You can find this value by checking the layer properties in QGIS and copying it over verbatim.

```bash
? Enter nodata value for raster or leave blank -3.3999999521443642e+38
```

You can import and then publish your data to AWS all in one step, but typically I default to `No` here so that I can ensure it's imported properly and the `keyStats` are properly calculated.  If you answer yes, you must have already done your first deploy of the project, or else the `datasets` bucket won't exist.  You will also need to have your `awscli` setup properly IAM user account credentials.

```bash
? Do you want to publish the datasource to S3 cloud storage? (Use 
arrow keys)
  Yes 
❯ No
```

At this point the import will proceed and various log output will be generated.

Do not be concerned about an error that an ".ovr" file could not be found. This is expected.  Once complete you will find:

* The output file `data/dist/octocorals.tif`
* An updated `project/datasources.json` file with a new entry at the bottom with a datasourceId of `octocorals`
* Also in this datasource object will be `keyStats` with a total `sum` of `432`.  You can run a `Raster layer statistics` report in the QGIS Processing Toolbox and compare the values as a final check.  If they don't match, verify you entered the correct `nodata` value.

If the import fails, try again double checking everything.  It is most likely one of the following:

* You aren't running Docker Desktop (required for running GDAL commands)
* You provided a source file path that doesn't point to a valid dataset
* You aren't using a file format supported by GDAL

# Create a Preprocessing function

ToDo: using global eez and land datasources

# Create a geoprocessing function

Geoprocessing projects have a number of npm scripts available. Run `npm run create:function`, and choose "Geoprocessing" for the function type. After following the prompts a template function implementation and unit test file will appear under `src/functions`, as well as a new entry in `geoprocessing.json`. Run `npm test` to run these new unit tests against your examples and verify the initialization of the project if you'd like.

To implement the geoprocessing function, modify the template to incoporate new spatial operations or data. The framework expects your function to accept a Sketch or Sketch Collection (GeoJSON will certain required properties), and it can return any json-serializable object. It can be very helpful to implement a Typescript interface definition to help debug your function and aid the development of the report client ui, and the template includes such a definition to start with.

# Create a report UI client

Client report UI's are React components that run in iframes within SeaSketch. To generate a new report, run `npm run create:client`. This will create a template under `src/clients/` along with a simple unit test and entry in `geoprocessing.json`. 

The framework uses [Storybook](https://storybook.js.org/) to provide a environment to test your client using the results of your geoprocessing functions run on `examples/sketches`. To start, run `npm run storybook`. Be sure to run `npm test` to generate or update test outputs before using the storybook.

# Build your project

A `build` of your application packages it for deployment so you don't have to build it until you are ready.  Specifically it:

* Checks all the Typescript code to make sure it's valid and types are used properly.
* Transpiles all Typescript to Javascript
* Bundles UI report clients into the `.build-web` directory
* Bundles geoprocessing and preprocessing functions into the `.build` directory.

Before you build, you should `npm run test` and make sure all tests are passing and the output of smoke tests hasn't changed unexpectedly.

To build your application run the following:

```bash
npm run build
```

## Debugging build failure

If the build step fails, you will need to look at the error message and figure out what you need to do.  Did it fail in building the functions or the clients?  99% of the time you should be able to catch these errors sooner.  If VSCode finds invalid Typescript code, it will warn you with files marked in `red` in the Explorer panel or with red markes and squiggle text in any of the files.

If you're still not sure try some of the following:

* Run your smoke tests, see if they pass
* When was the last time your build did succeed?  You can be sure the error is caused by a change you made since then either in your project code, by upgrading your geoprocessing library version and not migratin fully, or by changing something on your system.
* You can stash your current changes or commit them to a branch so they are not lost.  Then sequentially check out previous commits of the code until you find one that builds properly.  Now you know that the next commit cause the build error.

# Deploy your project

A `deploy` of your application uses [`aws-cdk`](https://aws.amazon.com/cdk/) to inspect your local build and automatically provision all of the necessary AWS resources as a single [CloudFormation](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/Welcome.html) stack.

This includes:

* S3 storage buckets for publishing datasources and containing bundled Report UI components
* Lambda functions that run preprocessing and geoprocessing functions on-demand
* A Gateway with REST API and Web Socket API for clients like SeaSketch to discover, access, and run all project resources over the Internet.
* A DynamoDB database for caching function results

For every deploy after the first, it is smart enough to compute the changeset between your local build and the published stack and modify the stack automatically.

## Setup AWS

You are not required to complete this step until you want to deploy your project and integrate it with SeaSketch.  Until then, you can do everything except `publish` data or `deploy` your project.

You will need to create an AWS account with an admin user, allowing the framework to deploy your project using CloudFormation. A payment method such as a credit card will be required.

Expected cost: [free](https://aws.amazon.com/free) to a few dollars per month.  You will be able to track this.

* Create an Amazon [AWS account] such that you can login and access the main AWS Console page (https://aws.amazon.com/premiumsupport/knowledge-center/create-and-activate-aws-account/).
* Create an AWS IAM [admin account](https://docs.aws.amazon.com/IAM/latest/UserGuide/getting-started_create-admin-group.html).  This is what you will use to manage projects.

Then install `awscli`, which will allow you to deploy your project.

## MacOS

* Install the [AWS CLI](https://docs.aws.amazon.com/cli/latest/userguide/cli-chap-install.html) and [configure](https://docs.aws.amazon.com/cli/latest/userguide/cli-configure-files.html) it with your IAM account credentials.

## Windows

Install [awscli for Windows](https://docs.aws.amazon.com/cli/latest/userguide/getting-started-install.html). This should establish a new or default AWS profile with admin credentials and configure it for use with your Windows shell environment.

Assuming your username is `alex`, confirm you now have the following files under Windows.

```bash
C:\Users\alex\.aws\credentials
C:\Users\alex\.aws\config
```

Now, open a Ubuntu shell and edit your bash environment variables to [point to those files](https://stackoverflow.com/questions/52238512/how-to-access-aws-config-file-from-wsl-windows-subsystem-for-linux/53083079#53083079).

Add the following to your startup `.bashrc` file.

```bash
export AWS_SHARED_CREDENTIALS_FILE=/mnt/c/Users/alex/.aws/credentials
export AWS_CONFIG_FILE=/mnt/c/Users/alex/.aws/config
```

[How do I do that?](Tipsandtricks#editing-your-startup-bash-script-in-ubuntu)

Now, verify the environment variables are set

```bash
echo $AWS_SHARED_CREDENTIALS_FILE
echo $AWS_CONFIG_FILE
```

## Confirm awscli is working

To check if awscli is configured run the following:

```bash
aws configure list
```

If no values are listed, then the AWS CLI is not configured properly.  Go back and check everything over for this step.

## Do the deploy

To deploy your project run the following:

```bash
npm run deploy
```

When the command completes, the stack should now be deployed.  It should print out a list of URL's for accessing stack resources.  You do not need to write these down.  You can run the `npm run url` command at any time and it will output the RestApiUrl, which is the main URL you care about for integration with SeaSketch. After deploy a `cdk-outputs.json` file will also have been generated in the top-level directory of your project with the full list of URL's. This file is not checked into the code repository.

Example:

```json
{
  "gp-fsm-reports-test": {
    "clientDistributionUrl": "abcdefg.cloudfront.net",
    "clientBucketUrl": "https://s3.us-west-2.amazonaws.com/gp-fsm-reports-test-client",
    "datasetBucketUrl": "https://s3.us-west-2.amazonaws.com/gp-fsm-reports-test-datasets",
    "GpRestApiEndpointBF901973": "https://tuvwxyz.execute-api.us-west-2.amazonaws.com/prod/",
    "restApiUrl": "https://tuvwxyz.execute-api.us-west-2.amazonaws.com/prod/",
    "socketApiUrl": "wss://lmnop.execute-api.us-west-2.amazonaws.com"
  }
}
```

### Debugging deploy

* If your AWS credentials are not setup and linked properly, you will get an error here.  Go back and [fix it](#setup-aws).
* The very first time you deploy any project to a given AWS data center (e.g. us-west-1), it may ask you to bootstrap cdk first.  Simply run the following:

```bash
npm run bootstrap
```

Then `deploy` again.

* If your deploy fails and it's not the first time you deployed, it may tell you it has performed a `Rollback` on the deployed stack to its previous state.  This may or may not be successful. You'll want to verify that your project is still working properly within SeaSketch.  If it's not you can always destroy your stack by running:

```bash
npm run destroy
```

Once complete, you will need to `build` and `deploy` again.

# Publish a datasource

# Create SeaSketch project and generate test sketches

...

# Running smoke tests

When generating geoprocessing function templates using npm scripts, two test files will also be created (e.g. `functions/myFunctionSmoke.test.ts` and `functions/myFunctionUnit.test.ts` ). The smoke tests have 2 objectives: make sure your function exists and write out the results of the runs with the example sketches. The unit tests execute the functions and can be used to test correct output values. All unit tests can be run using `npm test`. This template by default will run your function against all sketches in `examples/sketches` and save the output to `examples/output`, which will be used when debugging the geoprocessing clients. 

Be default, each smoke test will be added to the @smoke group, and unit tests will be added to the @unit group. (Groups are specified in the docstring at the top of the file). To pass flags from npm to jest during tests, separate the npm test command from the jest flags using '--'. For example, to run just the smoke or unit test groups, you can send the --group flag to jest:

```bash
npm test -- --group=smoke #run only the smoke tests in a project
```

You can also run a target test by using the -t option, for example, running just a test called 'areaTest':

```bash
npm test -- -t=areaTest #run target test 'areaTest'
```

## Using SeaSketch

## From GeoJSON

# Integration with SeaSketch

To integrate with SeaSketch, you should really have at least one `preprocessing` function, one `geoprocessing` function, and one report client.

all you need is your Rest API URL from your [deploy step](#deploy-your-project).

Now go to this URL in your browser.  You should see JSON output listing out all of your published assets.

[ToDo, SeaSketch steps]

![sketch class admin screenshot](https://user-images.githubusercontent.com/511063/79162748-a7ac3700-7d92-11ea-9f30-2272fea15299.png)

# Debugging unit tests

Each project you create includes a debug launcher which is useful for debugging your function.  With the geoprocessing repo checked out and open in VSCode, just add a breakpoint or a `debugger` call in one of your tests or in one of your functions, click the `Debug` menu in the left toolbar (picture of a bug) and select the appropriate package.  The debugger should break at the appropriate place.

# Populating the project with SeaSketch example inputs

Before working on any code your first step should be populating the project with example sketches. When added, your unit tests will automatically be run against these shapes and the client authoring environment will show them while working on ui outputs. These examples should be encoded as GeoJSON and can be downloaded from SeaSketch by using the *Export GeoJSON* context menu action.

```bash
  /examples/
    sketches/ # <-- examples used by geoprocessing functions
    features/ # <-- examples used by preprocessing functions
```

It's easy to generate these examples using SeaSketch, so be sure to make lots of examples that cover all edge cases. Will your function work with both Sketches and Sketch Collections? Then include both types. Maybe even include Sketches outside the project bounds to make sure error conditions are handled appropriately.

# Upgrading

When you create a geoprocessing project, it will be pinned to a specific version of the geoprocessing library in package.json.  You can update to the latest by running:

```bash
npm update @seasketch/geoprocessing@latest
```

You should then run `npm test` and `npm build` to see if anything is broken.  As long as this project is below version 1.0 then there could be breaking changes at any time but it should be limited to minor release increments (0.x) and not point releases (0.x.y).  Consults the [CHANGELOG](CHANGELOG.md) for tips on where to look, and what new features you can now take advantage of.

# Extending your project

# Setup an exising geoprocessing project

This use case is where a geoprocessing project already exists, but it was developed on a different computer.

## Link your source data

1. figure out [which option](#link-project-data) was used to bring data into your geoprocessing project, and follow the steps to set it up.

* Option 1, you're good to go, the data should already be in `data/src` and src paths in `project/datasources.json` should have relative paths pointing into it.
* Option 2, Look at `project/datasources.json` for the existing datasource paths and if your data file paths and operating system match you may be good to go.  Try re-importing your data as below, and if it fails consider migrating to Option 1 or 3.
* Option 3, you'll just need to symlink the `data/src` project directory to your data.  Make sure you point it to the right level of your data folder.  Check the src paths in `project/datasources.json`.  If for example the source paths start with `data/src/Data_Received/...` and your data directory is at `/Users/alex/Library/CloudStorage/Box-Box/ProjectX/Data_Received`, you want to create your symlink as such

```bash
ln -s /Users/alex/Library/CloudStorage/Box-Box/ProjectX data/src
```

Assuming `data/src` is now populated, you need to ensure everything is in order

2.Reimport your data

This will re-import, transform, and export your data to `data/dist`, which is probably currently empty.

```bash
npm run reimport:data
```

Say yes to reimporting all datasources, and no to publishing them (we'll get to that).

If you see error, look at what they say.  If they say datasources are not being found at their path, then something is wrong with your drive sync (files might be missing), or with your symlink if you used option 3.

If all is well, you should see no error, and `data/dist` should be populated with files. In the Version Control panel your datasources.json file will have changes, including some updated timestamps.

But what if git changes show a lot of red and green?

* You should look closer at what's happening.  If parts of the file are being re-ordered, that may just be because Javascript is being a little bit different in how it generates JSON files from the other computer.
* If you are seeing changes to your keyStats values however (area, sum, count), then your datasources may be different from the last person that ran it.  You will want to make sure you aren't using an outdated older version.  If you are using an updated more recent version, then convince yourself the changes are what you expect, for example total area increases or decreases.

What if you just can't your data synced properly, and you just need to move forward?

* If the project was deployed to AWS, then there will be a copy of the published data in the `datasets` bucket in AWS S3.
* To copy this data from AWS back to your `data/dist` directory use the following, assuming your git repo is named `fsm-reports-test`
  * `aws s3 sync s3://gp-fsm-reports-test-datasets data/dist`

# Subdivided datasources

If you have very large polygon datasets with very large complex polygons, the standard data import process, may not be sufficient.  An alternative is to use subdivision.  One day this should be integrated into `data:import` but for now it is completely separate.  This is the method that is used for the global `land` and `eez` datasources.

The purpose is to subdivide polygons into reasonably sized chunks stored in network storage (s3), create an spatial index of bundle locations, and then have Lambda functions load just the subset of the data they need for analysis in a particular region. Geoprocessing function handlers can then use these data services by creating a new `VectorDataSource`.  Instances of `VectorDataSource` can efficienctly fetch files for a bounding box and even cache them for use in requests for nearby regions.

![subdivision process](https://user-images.githubusercontent.com/511063/79161015-a0375e80-7d8f-11ea-87a9-0658777f2f90.jpg)

# Use docker geoprocessing workspace

To open a command in the geoprocessing workspace:

```bash
npm run workspace:shell
```

This will start the `gp-workspace` Docker container and open a terminal window that you can interact with.
It will also start a PostgreSQL database container. You can access this database using the `psql` command (no args) within the workspace, or from the host computer (such as using QGIS) on port 54320 using the credentials found in `data/docker-compose.yml`.
