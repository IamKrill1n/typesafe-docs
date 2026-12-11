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

# Interface: Usage

Token usage for a request.

## Properties

### input_tokens

```ts
readonly input_tokens: number | null;
```

Number of input tokens used, or `null` when the API did not report it.

***

### output_tokens

```ts
readonly output_tokens: number | null;
```

Number of output tokens used, or `null` when the API did not report it.

This documentation is built and hosted on [Mintlify](https://mintlify.com), a developer documentation platform.
