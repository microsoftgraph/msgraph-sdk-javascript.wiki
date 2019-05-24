## Polyfill only when required

Library is used to ship with polyfills for **fetch** and **promise** and now we took a smart decision not to ship the polyfills neither to import them into the code. This gives more space for the users of the library to take actions regarding polyfills according to their need.

Having said that, this particular migration requires some ground work from your side.
* Node environment - if you are using the library in node server you want polyfill [`fetch`](https://developer.mozilla.org/en-US/docs/Web/API/Fetch_API)

Change code in 1.x.x like,

```typescript
import { Client } from "@microsoft/microsoft-graph-client";

//Or

const MicrosoftGraph = require("@microsoft/microsoft-graph-client");
```

to code in 2.x.x like,

```typescript
import "isomorphic-fetch";
import { Client } from "@microsoft/microsoft-graph-client";

//Or

require("isomorphic-fetch");
const MicrosoftGraph = require("@microsoft/microsoft-graph-client");
```