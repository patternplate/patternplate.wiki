# Patternplate

The patternplate wiki serves as place for additional documentation, getting started and troubleshooting guides that do not fit in the general documentation.

## Upgrade guides

### Upgrade to version 1.0
#### Default pattern configuration
- The default pattern formats configuration is gone
- All projects are affected
- If you used the default configuration extensively you can use the [legacy-defaults](https://github.com/sinnerschrader/patternplate-legacy-defaults) helper to use them with `1.0`

  ```js
  // configuration/patternplate-server/patterns.js
  const defaults = require('patternplate-legacy-defaults');
  const merge = require('lodash.merge');
  module.exports = merge({}, defaults.patterns, {});
  ```
- **Recommended**: Provide explicit configuration instead

  ```js
  // configuration/patternplate-server/patterns.js
  module.exports = {
    formats: {
      css: {
        transforms: [] // pass css without transformation
      },
      jsx: {
        displayName: 'Markup', // show as "Markup" in interface
        transforms: ['react', 'react-to-markup'],
      },
      js: {
        transforms: ['browserify']
      }
    }
  };
  ```

#### Default transforms

#### Tasks

#### Task configuration merging

#### Deployments

#### Implicit imports 
- The former deprecations now throw errors
  ```js
  <div className="pattern-demo">
    <Pattern /> {/* throws! */}
  </div>
  ```

- Import dependencies explicitly

  ```js
  import Pattern from 'Pattern'; // < do this!
  <div className="pattern-demo">
    <Pattern />
  </div>
  ```

### Upgrade to version 0.16
#### Implicit imports
- Implicit imports have been deprecated for all formats.

  ```js
  <div className="pattern-demo">
    <Pattern /> {/* deprecated! */}
  </div>
  ```

- You are affected
- Import dependencies explicitly

  ```js
  import Pattern from 'Pattern'; // < do this!
  <div className="pattern-demo">
    <Pattern />
  </div>
  ```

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