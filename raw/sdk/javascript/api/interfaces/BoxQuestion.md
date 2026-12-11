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

# Interface: BoxQuestion

A question that locates what its instructions describe in the request's image.

## Properties

### instructions?

```ts theme={null}
optional instructions?: EntryType;
```

What to locate, as text, an asset, a JSON object, or an array; optional or `null`.

***

### type

```ts theme={null}
type: "box";
```


This documentation is built and hosted on [Mintlify](https://mintlify.com), a developer documentation platform.