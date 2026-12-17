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

# Model changelog

> The principal changes in each Jev release.

Each entry lists what changed in a Jev release. For the models you can call today, their prices and context limits, see [Models](https://docs.typesafe.ai/models.md). For the shortcomings that remain, see [Model jaggedness](https://docs.typesafe.ai/model-jaggedness.md).

**Jev 1.16**

December 16, 2026

* Model ID `jev-1.16.0`.
* Jev 1.16 is the first [LTSafe](https://docs.typesafe.ai/models.md#long-term-support) model, with a guaranteed 24-month lifespan. Additionally, we’ll give you at least 12 months’ notice before retiring Jev 1.16 or any future LTSafe model. [Pin Jev 1.16](https://docs.typesafe.ai/models.md#pinning-a-model-version) to keep using this version.
* Improved [images](https://docs.typesafe.ai/images.md) and [long-context](https://docs.typesafe.ai/models.md#long-context) handling. Both features remain opt-in through their Danger Zone headers (`TypeSafe-Danger-Zone-Images: true` and `TypeSafe-Danger-Zone-Long-Context: true`).
* Answers and probabilities can shift between model versions. If you have tuned probability or confidence thresholds on Jev 1.14 or Jev 1.13, evaluate `jev-1.16.0` on your own test data before migrating.
* Jev 1.14 and Jev 1.13 remain available and are not being deprecated with this release.

**Jev 1.14**

October 14, 2026

* Model ID `jev-1.14.0`.
* Better multilingual support.
* New [Box](https://docs.typesafe.ai/primitives/box.md) question type, which finds where something is in an image and answers with a bounding box. Box questions require Jev 1.14 or later.
* [Images](https://docs.typesafe.ai/images.md) can go in the `state`, `instructions`, or `criteria` of a request. This also works on Jev 1.13.
* [Long context](https://docs.typesafe.ai/models.md#long-context) raises both context limits to 262k tokens for requests that send the long-context header. This also works on Jev 1.13.


This documentation is built and hosted on [Mintlify](https://mintlify.com), a developer documentation platform.