## Default pattern configuration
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
- The transform packages formerly installed by default are no direct dependencies of patternplate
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

## Tasks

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