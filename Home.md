# Patternplate

The patternplate wiki serves as place for additional documentation, getting started and troubleshooting guides that do not fit in the general documentation. 

## Supported versions

We maintain full support for the current major release and the latest feature release of the previous major. Currently officially supported versions are:

* [1.0](https://github.com/sinnerschrader/patternplate/releases/tag/v1.0.0)
* [0.18](https://github.com/sinnerschrader/patternplate/releases/tag/v0.18.0)

## Upgrade guides

* [to version 1.0](https://github.com/sinnerschrader/patternplate/wiki/Upgrade-to-version-1.0)
* [to version 0.16](https://github.com/sinnerschrader/patternplate/wiki/Upgrade-to-version-0.16)


## Troubleshooting

### Updating to React`@15`

#### Symptoms
When updating your patternplate project to react`@15` and react-dom`@15`
you'll see an error message like this during startup:

```
silly patternplate-client Draining boot logger queue...
~/node_modules/patternplate/binary/patternplate.js:34
		throw err;
		^

Error: Cannot find module 'react/lib/Object.assign'
```

#### Solution
Install react-router at a `>=1.0.0` version into your project:

```
npm install --save react-router
```

#### Explanation
This is caused by react-router`@0.13` included in the patternplate-client packages. react-router defines React as a `peerDependency`. When installing a React version incompatible to react-router`@0.13`, this leads to the following structure in `node_modules`:

```bash
node_modules
|- react-router@0.13
|- patternplate-client
|  |- react@0.13
|- react@15 # react-router looks for react here
```

Although the React version compatible to react-router is installed as dependency of `patternplate-client`, `react-router` will resolve imports to `react` to react`@15`. Which in turn leads to the error message.

To solve this we need to force the react-router version used by patternplate-client to use the correct react version. We can do so by installing an incompatible `react-router` version into our project:

```
npm install --save react-router@>=1
```

This yields the following structure in `node_modules`:

```bash
node_modules
|- react-router@>=1
|- patternplate-client
|  |- react@0.13 # react-router looks for react here
|  |- react-router@0.13 
|- react@15
```

react-router now has the correct react version as peer. Problem solved.