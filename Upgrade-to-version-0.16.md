|:warning:||
|:---:|---|
| **Warning** | [patternplate 0.16](https://github.com/sinnerschrader/patternplate/releases/tag/v0.16.0) is no longer supported officially |

[patternplate 0.16](https://github.com/sinnerschrader/patternplate/releases/tag/v0.16.0)introduced the first deprecation of the project: Implicitly imported dependencies in `.jsx` files are no longer endorsed.

* patternplate v0.16 is not supported. The oldest supported version is [0.18](https://github.com/sinnerschrader/patternplate/releases/tag/v0.18.0)
* [Release notes](https://github.com/sinnerschrader/patternplate/releases/tag/v1.0.0)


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