---
agent:
  instructions: Use this search API to find relevant content across this site with keywords or natural-language queries, instead of crawling individual pages. Results are returned in Markdown.
  endpoint: https://docs.typesafe.ai/.well-known/search?q={query}
  method: GET
  documentation: https://developers.cloudflare.com/ai-search/how-to/search-for-agents/
---

> ## Documentation Index
> Fetch the complete documentation index at: https://docs.typesafe.ai/llms.txt
> Use this file to discover all available pages before exploring further.

# Interface: Logger

Log methods accepting a message and structured values; compatible with `console`.

## Methods

### debug()

```ts theme={null}
debug(message, ...args): void;
```

#### Parameters

##### message

`string`

##### args

...`unknown`\[]

#### Returns

`void`

***

### error()

```ts theme={null}
error(message, ...args): void;
```

#### Parameters

##### message

`string`

##### args

...`unknown`\[]

#### Returns

`void`

***

### info()

```ts theme={null}
info(message, ...args): void;
```

#### Parameters

##### message

`string`

##### args

...`unknown`\[]

#### Returns

`void`

***

### warn()

```ts theme={null}
warn(message, ...args): void;
```

#### Parameters

##### message

`string`

##### args

...`unknown`\[]

#### Returns

`void`


This documentation is built and hosted on [Mintlify](https://mintlify.com), a developer documentation platform.