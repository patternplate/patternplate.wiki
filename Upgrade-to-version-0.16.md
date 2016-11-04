[patternplate 0.16](https://github.com/sinnerschrader/patternplate/releases/tag/v0.16.0) introduced the first deprecation of the project: Implicitly imported dependencies in `.jsx` files are no longer endorsed.

## Implicit imports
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