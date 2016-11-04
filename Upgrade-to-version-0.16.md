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