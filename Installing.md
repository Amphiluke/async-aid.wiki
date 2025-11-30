The `async-aid` library is available on npm and so is installable as a dependency:

```shell
npm install --save async-aid
```

In browsers, you may import the library from popular CDNs like UNPKG or jsDelivr:

```javascript
import * as asyncAid from 'https://unpkg.com/async-aid';
```

In projects under bundlers control, you may benefit from [tree shaking](https://developer.mozilla.org/en-US/docs/Glossary/Tree_shaking) when using a *named import*:

```javascript
import {createCacher, resetCacher} from 'async-aid';
```
