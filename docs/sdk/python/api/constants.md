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

# Constants

> Default settings and environment variable names for the TypeSafe Python SDK.

## typesafe_sdk.constants

Public environment-variable names and client defaults.

### API_KEY_ENV

`module-attribute`

```python
API_KEY_ENV = 'TYPESAFE_API_KEY'
```

Environment variable for the API key.

### BASE_URL_ENV

`module-attribute`

```python
BASE_URL_ENV = 'TYPESAFE_BASE_URL'
```

Environment variable for the API base URL.

### DEFAULT_MODEL_ENV

`module-attribute`

```python
DEFAULT_MODEL_ENV = 'TYPESAFE_DEFAULT_MODEL'
```

Environment variable for the default model.

### LOG_LEVEL_ENV

`module-attribute`

```python
LOG_LEVEL_ENV = 'TYPESAFE_LOG_LEVEL'
```

Environment variable for the logging level.

### DEFAULT_BASE_URL

`module-attribute`

```python
DEFAULT_BASE_URL = 'https://api.typesafe.ai'
```

Default API base URL.

### DEFAULT_MODEL

`module-attribute`

```python
DEFAULT_MODEL = 'jev-latest'
```

Default model name.

### DEFAULT_TIMEOUT

`module-attribute`

```python
DEFAULT_TIMEOUT = 10.0
```

Default timeout in seconds for each HTTP operation.

This documentation is built and hosted on [Mintlify](https://mintlify.com), a developer documentation platform.
