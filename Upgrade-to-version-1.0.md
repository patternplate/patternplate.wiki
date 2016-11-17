This is the upgrade guide for projects migrating from version `0.x` patternplate projects to `1.0`. 
patternplate v1.0 contains the first breaking changes since patternplate `0.1`.

* patternplate v1.0 is in the official support range
* [Release notes](https://github.com/sinnerschrader/patternplate/releases/tag/v1.0.0)

## Default pattern configuration
- patternplate historically shipped with a big and opinionated default `pattern.formats` configuration
- The default pattern formats configuration is gone and is not replaced by an equivalent
- **All projects are affected**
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

## Default transforms configuration
- patternplate historically shipped with a big and opinionated default `transforms` configuration
- The default transforms configuration is gone and is not replaced by an equivalent
- **All projects are affected**
- If you used the default configuration extensively you can use the [legacy-defaults](https://github.com/sinnerschrader/patternplate-legacy-defaults) helper to use them with `1.0`

  ```js
  // configuration/patternplate-server/transforms.js
  const defaults = require('patternplate-legacy-defaults');
  const merge = require('lodash.merge');
  module.exports = merge({}, defaults.transforms, {});
  ```
- **Recommended**: Provide explicit configuration instead

  ```js
  // configuration/patternplate-server/transforms.js
  module.exports = {
    react: {
      inFormat: 'jsx',
      outFormat: 'js'
    }
  };
  ```

## Default transforms
- All transforms mentioned in the removed `.transforms` configuration were dependencies of patternplate
- patternplate now ships without any transforms
- **All projects are affected**
- Patternplate will try to load a npm package for each key found in the transforms config:

  ```js
  // configuration/patternplate-server/transforms.js
  module.exports = {
    react: {}, // => require('patternplate-transform-react')
    less: {} // => require('patternplate-transform-less')
  };
  ```

- All projects are affected
- **Recommended** Install all needed transform packages explicitly.

  ```
  npm install --save-dev patternplate-transform-react patternplate-transform-react-to-markup
  ```

## Renamed all tasks 
- The builtin `patternplate-console` tasks where available under wildly different naming schemes
- The naming scheme now is `patternplate-console build-${taskName}`
- **All projects using the `bundles` or `commonjs` tasks are affected**
- Use tasks via their new names

  | 0.x      | 1.x            |
  |:---------|:---------------|
  | commonjs | build-commonjs |
  | bundles  | build-bundles  |

## Removed build-archive task
- The `build-archive` task was introduced to make archiving artifacts in folders containing variable basename fragments such as `bundles-v0.10.1-815ae98` easier
- Removed the `build-archive` task without replacement
- **All projects using `build-archive` are affected**
- As build tasks no longer add fingerprinting such as git hashes or package versions to output directories you can use an external utility for archiving easily. 

  ```json
  {
    "scripts": {
      "release:bundles": "patternplate-console build-bundles && tar -zcvf bundles-$npm_package_version.tar.gz build/build-bundles",
      "release:commonjs": "patternplate-console build-commonjs && npm pack build/build-commonjs"
    }
  }
  ```

## Removed build-cache task
- The `build-cache` tasks was intended to build a static cache written to `./.cache`. This cache was used when starting patternplate in `NODE_ENV=production`, making the interface performance suitable for production
- The build-cache task has been removed without a direct replacement per se
- **All projects deploying are Living Styleguide interface are affected**
- The blessed approach to deploy the interface is to copy the artifacts of `patternplate-console build-interface` to a static webserver. Github Pages is supported, too:

  ```json
  {
    "scripts": {
      "release:interface": "patternplate-console build-interface && cp -r build/build-interface docs/$npm_package_version"
    }
  }
  ```

## Removed build "gateway" task
- The `build` tasks bundled all available `patternplate-console` tasks into one
- It has been removed without replacement
- **All projects using `build` are affected**
- Call available tasks as needed

## build-bundles builds to build/build-bundles instead of fingerprinted directory
- The `build-bundles` task fingerprinted output directories in a schema like `bundles-${gitHash}-${npmVersion}`
- It now builds to `build/build-bundles` and overwrites older artifacts
- **All projects using `build-bundles` are affected**
- Move former artifact out of the way if needed

## build-commonjs builds to build/build-commonjs
- The `build-commonjs` task built to `distribution`
- It now builds to `build/build-commonjs`
- **All projects using `build-commonjs` are affected**

## Task configuration locations
- Tasks read configuration from various resources and merged them in the past
- Tasks no longer read configuration from `${taskName}.js` or `build.js`, but use `tasks.js` instead
- **All projects building technical artifacts are affected**
- All task configurations goes into `tasks.js`:

  ```
  module.exports = {
    'build-commonjs': {},
    'build-bundles': {}
  };
  ```

## Task configuration merging
- The configuration used for build tasks used to be merged on the configuration found in `patterns.js` and `transforms.js`. 
- Tasks no longer inherit the general patterns and transforms config
- **All projects building technical artifacts are affected**
- Configure `patterns` and `transforms` for each task:

  ```js
  // configuration/patternplate-server/tasks.js
  module.exports = {
    'build-commonjs': {
      patterns: {},
      transforms: {}
    },
    'build-bundles': {
      patterns: {},
      transforms: {}
    }
  };
  ```

## Implicit imports 
- The [former deprecation](https://github.com/sinnerschrader/patternplate/wiki/Upgrade-to-version-0.16) now throws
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

## Component auto mount
- The configuration for auto mounting components was deduced from other config in the past
- Auto mounting components need dedicated config now
- **Projects taking advantage of auto mounting are affected**
- Configure `patterns.mount`:

  ```js
  // configuration/patternplate-server/patterns.us
  modulex.exports = {
    mount: {
      format: 'jsx',
      name: 'Component',
      transforms: ['babel', 'react-mount', 'browserify']
    }
  };
  ```