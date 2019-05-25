## Polyfill only when required

Library is used to ship with polyfills for **fetch** and **promise** and now we took a smart decision not to ship the polyfills neither to import them into the code. This gives more space for the users of the library to take actions regarding polyfills according to their need.

Having said that, this particular code change requires some ground work from your side.
* Node environment - if you are using the library in node server you want polyfill [`fetch`](https://developer.mozilla.org/en-US/docs/Web/API/Fetch_API).

Code in 1.x.x,

```typescript
import { Client } from "@microsoft/microsoft-graph-client";

//Or

const MicrosoftGraph = require("@microsoft/microsoft-graph-client");
```

should be changed to code in 2.x.x like,

Note: Choice of fetch polyfill is not restricted to "isomorphic-fetch", you can choose your preferred choice.
```cmd
npm i -S "isomorphic-fetch";
```

```typescript
import "isomorphic-fetch";
import { Client } from "@microsoft/microsoft-graph-client";

//Or

require("isomorphic-fetch");
const MicrosoftGraph = require("@microsoft/microsoft-graph-client");
```

* Browser Environment - if your are using the library in a web application you might wanna polyfill [fetch](https://developer.mozilla.org/en-US/docs/Web/API/Fetch_API) [[check compatibility](https://developer.mozilla.org/en-US/docs/Web/API/Fetch_API#Browser_compatibility)] and [promise](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise) [[check compatibility](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise#Browser_compatibility)] based on compatibility of browsers in which your application is supported.

Code in 1.x.x,

```html
<script type="text/javascript" src="https://cdn.jsdelivr.net/npm/@microsoft/microsoft-graph-client/lib/graph-js-sdk-web.js"></script>

<!--or-->

<script type="text/javascript" src="https://cdn.jsdelivr.net/npm/@microsoft/microsoft-graph-client/lib/graph-js-sdk-core.js"></script>
```

Should be change to code in 2.x.x like,

```html
<script type="text/javascript" src="https://cdn.jsdelivr.net/npm/@microsoft/microsoft-graph-client/lib/graph-js-sdk.js"></script>

<!--
    If your application's supported browsers doesn't have support for polyfill, fetch then add the below files
    NOTE: The polyfills are not restricted to below, you can add your own choice of polyfills
-->

<!-- polyfilling promise -->
<script type="text/javascript" src="https://cdn.jsdelivr.net/npm/es6-promise/dist/es6-promise.auto.min.js"></script>

<!-- polyfilling fetch -->
<script type="text/javascript" src="https://cdn.jsdelivr.net/npm/whatwg-fetch/dist/fetch.umd.min.js"></script>
```