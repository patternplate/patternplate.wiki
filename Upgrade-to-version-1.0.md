## Default pattern configuration
- patternplate historically shipped with a big and opinionated default `pattern.formats` configuration
- The default pattern formats configuration is gone and is not replaced by an equivalent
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

## Default transforms configuration
- patternplate historically shipped with a big and opinionated default `transforms` configuration
- The default transforms configuration is gone and is not replaced by an equivalent
- All projects are affected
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

## Removed build-archive task
- The `build-archive` task was introduced to make archiving artifacts in folders containing variable basename fragments such as `bundles-v0.10.1-815ae98` easier
- Removed the `build-archive` task without replacement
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
- Call available tasks as needed

## build-bundles builds to build/build-bundles instead of fingerprinted directory
- The `build-bundles` task fingerprinted output directories in a schema like `bundles-${gitHash}-${npmVersion}`
- It now builds to `build/build-bundles` and overwrites older artifacts
- Move former artifact out of the way if needed

## build-commonjs builds to build/build-commonjs
- The `build-commonjs` task built to `distribution`
- It now builds to `build/build-commonjs`

## Task configuration merging

## Deployments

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