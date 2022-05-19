- [Contributing](#contributing)
  - [Quickstart](#quickstart)
  - [Installation](#installation)
  - [Editor setup and style guidelines](#editor-setup-and-style-guidelines)
    - [Extensions](#extensions)
  - [Make code changes](#make-code-changes)
  - [Debugging](#debugging)
    - [Debugging Functions](#debugging-functions)
  - [Storybook components](#storybook-components)
  - [Testing integration with project implementations](#testing-integration-with-project-implementations)

# Contributing

To contribute to @seasketch/geoprocessing please create a new branch for feature work and a pull request when ready to merge into master. Setting up your development environment as detailed below will make for a smoother process.

## Quickstart

* `npm install` - installs dependencies and runs postinstall scripts for all packages using `lerna bootstrap`
* `npm test` - runs test suite for all packages
* `npm run clean` - clean up build artifacts by recursively removing files and directories not under version control including git ignored files.

## Installation

This repository is setup as a "monorepo" managed by [Lerna](https://github.com/lerna/lerna), with two packages under `packages/`. These include the geoprocessing library itself and an example project that can be used to test functionality. To work on the library, checkout the repo and run the install script.  This will install lerna, bootstrap each package, and prepare an initial build of the geoprocessing library.

```sh
git clone https://github.com/seasketch/geoprocessing.git
cd geoprocessing
npm install
```

You should now be able to run unit tests for all packages
```sh
npm run test
```

## Editor setup and style guidelines

You can use whatever code editor you want, however [VS Code](https://code.visualstudio.com/) provides some nice nice features for Typescript development and this project is configured to take advantage of them.  To start using them, simply open the root folder of this repo in VS Code.
* autocompletion
* built-in type docs
* hide generated files
* run build steps, etc
* geojson file Intellisense and error detection - open a file and hover over features and red error squiggles to get information

### Extensions

A number of VSCode extensions are also recommended by the workspace for installation.  If you are not prompted to install, you will need to go to the Extensions screen and look for the `Workspace recommended`.  You can filter for this.

![Install All extensions screenshot](https://user-images.githubusercontent.com/511063/79138662-be8a6380-7d69-11ea-96f4-20a759192434.png)

* TSLint - provides 
* Prettier - automatic code formatting on save
* Map preview - open a geojson file and click the globe icon to view the features on a map in another vscode tab

## Make code changes

Any changes you make to the Typescript code in `src` won't be reflected in the Javascript code in `dist` until you compile it.  You can do this a few different ways.  Watch modes are useful for active development, new changes will be compiled automatically as you go.

VS Code - Press Command+Shift+B to open the build menu
* `geoprocessing build` - build core library
* `geoprocessing build scripts` - build scripts only
* `geoprocessing watch` - build core library and watch for changes
* `geoprocessing watch scripts` - build scripts only and watch for changes

CLI - from packages/geoprocessing folder
* `npm run prepare` - compile core Typescript library and scripts using `tsc`.  Also runs automatically on initial install and publish
* `npm run watch` - build core library and watch for changes
* `npm run watch:scripts` - build scripts only and watch for changes

## Debugging

The geoprocessing library and example-project both provide debug launchers for their test suite, just as the project template does.  With the geoprocessing repo checked out and open in VSCode, just add a breakpoint or a `debugger` call in one of the core tests, click the `Debug` menu in the left toolbar (picture of a bug) and select the appropriate package.  The debugger should break at the appropriate place.

### Debugging Functions

As you build report functions, using console logging or inspecting with a VSCode debugger may not be enough.  You may want to make sure the output is properly formatted JSON/GeoJSON, or looks appropriate on a map, or try using the file in another software library. Here's a simple workflow that can make this easier:
* Write a unit test that calls your function
* In your function, use the `toJsonFile` helper to write out any Javascript object to a nicely formatted file.
* If you output a `.geojson` file you can open it in vscode, check for errors, and view it using the Map Preview extension.
* Make any necessary changes to your code and run the test again to regenerate the files.
* Clean up your temporary files when done

## Storybook components

The framework has it's own storybook project that can be launched using `npm run storybook`. These components and their stories can be found under `packages/geoprocessing/components/`. As common ui patterns are developed the intention is to create a library of useful components with good documentation that report authors can use.

## Testing integration with project implementations

Testing modifications to the framework, particularly build steps, can be tricky because of the varying environments under which the code may run. A good methodology is to first create unit tests and verify that they run, then modify `packages/example-project` and its unit tests and verify the tests run and `npm run build` steps work. It is not uncommon for these steps to pass and for bugs to still appear after publishing of the framework, so manual testing after publishing should be done as well.

To test with projects other than `example-project` on your local machine, npm link is a handy tool. From within `packages/geoprocessing` run the command `npm link`. This will make the library available to other packages locally (assuming the same version of node. watch out nvm users!). Then change to you project directory and run `npm link @seasketch/geoprocessing`. Any changes you make to the library will automatically be reflected in your geoprocessing implementation. Just watch out for a couple common problems:

  1. Make sure VSCode is running the two build processes, and they complete without errors. Implementations import code from `dist/`, not the source typescript files.
  2. Running npm install within your geoprocessing project can interact oddly with npm link and produce errors. If you suspect problems redo the linking process again after all your installs. You will need to run `npm unlink @seasketch/geoprocessing --no-save` in your project directory.  You can then try and relink.
  
  Further link troubleshooting steps:
  * If still issue you can fully unlink and relink the geoprocessing project as a global npm package. `npm unlink @seasketch/geoprocessing` in the geoprocessing package.  If you run `npm list -g --depth 0` and still see the geoprocessing package globally then also run `npm unlink -g @seasketch/geoprocessing`.  Now follow the complete steps again to relink.
  * If still issue, then consider also deleting your `node_modules` directory and `package-lock.json` file in your project directory to start fresh as they may have been put into an incosistent state by the linking.