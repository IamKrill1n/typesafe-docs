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

# Made with Jev

> Working projects built on Jev, and how each one works.

Each page shows a project running, then explains how it works: the questions it asks Jev, how it groups them into requests, and what its code does with the answers.

> [card] [Airbnb listing search](https://docs.typesafe.ai/demos/airbnb-listing-search.md)
>
> Describe a stay in plain English and get the 10 best of 1,000 Cape Town listings in about a second, from a formula in Google Sheets. Choice questions shortlist 50 listings and Score questions rank them, in 11 requests instead of 1,000.

> [card] [Smart home assistant](https://docs.typesafe.ai/demos/smart-home.md)
>
> An assistant for requests like "Turn off all of the lights in the house". It asks Jev every question it might need in one call, and code ignores the answers that don't apply. It calls an LLM to split a request that asks for several actions, and to reply to general questions or chat.

> [card] [Web search answers](https://docs.typesafe.ai/demos/web-search-answers.md)
>
> Answer questions from a web search API with seven small Jev decisions in front of the answer: whether to search, which results to read, which are copies, when to stop, and when a name has two meanings.

> [card] [Content audit](https://docs.typesafe.ai/demos/content-audit.md)
>
> Score all 279 pages of the Django docs on 45 questions each in about 4 seconds, then turn the answers into a fix-first list, quick wins, and Divio types. A deep scan finds typos down to the sentence.

> [card] [Generative UI](https://docs.typesafe.ai/demos/generative-ui.md)
>
> An HR portal that shows the forms and information a message calls for as you type it. Each time you stop typing, the app sends one Jev request with 23 questions. They ask how likely it is that the message needs each of the portal's components, and which value goes in each form field. Jev picks each value from options that the app supplies.

To build your own project step by step, with code you can run, see the [cookbooks](https://docs.typesafe.ai/cookbooks.md).

> [!TIP]
>
> If you've built a project with Jev that belongs on this page, tell us on [Discord](https://discord.gg/typesafe).

This documentation is built and hosted on [Mintlify](https://mintlify.com), a developer documentation platform.
