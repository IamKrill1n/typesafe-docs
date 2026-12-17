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

# Regional endpoints

> Choose automatic routing or restrict API request processing to the United States.

## Automatic routing

The default endpoint, `api.typesafe.ai`, automatically selects a processing region based on your location and current service load. TypeSafe does not guarantee that successive requests are processed in the same region.

## Region-locked endpoints

If your organization requires processing within a specific region, use a region-locked endpoint. The US endpoint, `api.us.typesafe.ai`, processes requests only in the United States.

Requests to a region-locked endpoint cost **1.1× the applicable [model rate](https://docs.typesafe.ai/models.md#current-models)**.

| API base URL | Processing region | Price multiplier |
| :- | :- | :- |
| `https://api.typesafe.ai` | Automatic | 1× |
| `https://api.us.typesafe.ai` | United States only | 1.1× |

## Configure US-only processing

Set the API base URL to `https://api.us.typesafe.ai`. The request path and body stay the same. These examples call `POST /v1/systemone` using the US endpoint.

```bash cURL theme={null}
curl https://api.us.typesafe.ai/v1/systemone \
  -H "Authorization: Bearer $TYPESAFE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "jev-latest",
    "state": "Our API integration started returning 500 errors about 20 minutes ago.",
    "questions": {
      "is_urgent": {
        "type": "noul",
        "instructions": "Does the message convey urgency or time-sensitivity?"
      }
    }
  }'
```

```python Python theme={null}
from typesafe_sdk import Noul, TypeSafeClient

with TypeSafeClient(base_url="https://api.us.typesafe.ai") as client:
    response = client.system_one(
        state="Our API integration started returning 500 errors about 20 minutes ago.",
        questions={
            "is_urgent": Noul(
                instructions="Does the message convey urgency or time-sensitivity?",
            ),
        },
    )
    print(response.nouls["is_urgent"].noul)
```

```typescript JavaScript theme={null}
import { noul, TypeSafeClient } from "@typesafe-ai/sdk";

const client = new TypeSafeClient({
  baseURL: "https://api.us.typesafe.ai",
});

const response = await client.systemOne({
  state: "Our API integration started returning 500 errors about 20 minutes ago.",
  questions: {
    is_urgent: noul("Does the message convey urgency or time-sensitivity?"),
  },
});

console.log(response.answers.is_urgent.noul);
```

In both the Python and JavaScript SDKs, you can also set the `TYPESAFE_BASE_URL` environment variable instead of passing the base URL in code:

```bash theme={null}
export TYPESAFE_BASE_URL="https://api.us.typesafe.ai"
```

An explicit `base_url` (Python) or `baseURL` (JavaScript) argument overrides `TYPESAFE_BASE_URL`.


This documentation is built and hosted on [Mintlify](https://mintlify.com), a developer documentation platform.