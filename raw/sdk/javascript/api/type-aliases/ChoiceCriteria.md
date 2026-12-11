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

# Type Alias: ChoiceCriteria

```ts theme={null}
type ChoiceCriteria = object;
```

Labels mapped to descriptions, or `null` for undescribed labels.

## Index Signature

```ts theme={null}
[label: string]: EntryType
```


This documentation is built and hosted on [Mintlify](https://mintlify.com), a developer documentation platform.