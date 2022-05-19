# Publishing

To publish a new release of the framework, make sure you are in the `master` branch with no outstanding code changes. Then run the following:
```sh
npm run publish:stable
```

By default, a stable release will be tagged as `latest` so that users installing from npm will get it by default.

Please follow [semantic versioning conventions](https://semver.org/).  This will generate new build artifacts in the `dist` folder first using the `prepare` script.

## Alpha and Beta Canary Releases

You can also publish `alpha` or `beta` canary releases out-of-band to quickly test new features and publish them, without bumping the version number. These releases are not tagged as `latest`, so they aren't installed unless a user targets them specifically.  Make sure that you create them from the dev branch.

```sh
npm run publish:alpha:canary
npm run publish:beta:canary
```

Assuming the current GP version is say 0.15.0, and you've made 5 commits to the dev branch since the last release, this should publish a minor canary release called `0.15.1-alpha.5` or `0.15.1-beta.5`.  As you push more commits to the dev branch, you can publish again at any time and the commit number will increment so that there isn't a name collision.

## Experimental Releases

If you want to work on a feature outside of dev in a feature branch, and publish it and test it, you can publish it as an `experiment`.  Make sure that you publish it from a feature branch, typically with the same name you will give your experiment.

```sh
EXPERIMENT_ID=my_branch_name npm run publish:experimental:canary
```

Assuming your branch name is `node16-webpack5`, the current GP version is 0.15.0, and your feature branch is 28 commits ahead of the last release tag, this should publish a minor release called `0.15.1-experimental-node16-webpack5.28`. As you push more commits to your experimental branch, you can publish again at any time and the commit number will increment so that there isn't a name collision.
