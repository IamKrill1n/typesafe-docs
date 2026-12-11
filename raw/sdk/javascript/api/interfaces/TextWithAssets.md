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

# Interface: TextWithAssets

Text from a `withAssets` tagged template, with the assets interpolated into it.

## Properties

### assets

```ts theme={null}
readonly assets: readonly Image[];
```

The assets interpolated into the text, including those in nested `withAssets` text.

***

### text

```ts theme={null}
readonly text: string;
```

The text, with each asset replaced by its reference.

## Methods

### toJSON()

```ts theme={null}
toJSON(): string;
```

The text, written by `JSON.stringify` wherever this value appears in a request.

#### Returns

`string`

***

### toString()

```ts theme={null}
toString(): string;
```

#### Returns

`string`


This documentation is built and hosted on [Mintlify](https://mintlify.com), a developer documentation platform.