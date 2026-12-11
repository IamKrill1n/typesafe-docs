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

# Integrations

> Use Jev from the agent frameworks you already build with.

Each integration starts with a quickstart that makes one Jev request through the framework, then a cookbook that builds something with it.

## LangChain

[LangChain](https://docs.langchain.com/oss/python/langchain/overview) is a framework for building LLM apps and agents. Its `TypeSafeClassifier` class lets your code, or LangChain's middleware, ask Jev a [Noul, Choice or Score](https://docs.typesafe.ai/primitives) question.

| Cookbook | What you build | Needs |
| - | - | - |
| [Quickstart](https://docs.typesafe.ai/cookbooks/langchain_quickstart.md) | One question to Jev, no agent | TypeSafe key |
| [Tool-call safety gate](https://docs.typesafe.ai/cookbooks/langchain_safety_gate.md) | An agent that asks Jev before each tool call | TypeSafe and OpenAI keys |

## Pydantic AI

[Pydantic AI](https://pydantic.dev/pydantic-ai) is a Python framework for building agents with typed outputs. Set the agent's model to `typesafe:jev-latest`, and each output field, and each choice of tool, becomes a [Noul, Choice or Score](https://docs.typesafe.ai/primitives) question for Jev.

| Cookbook | What you build | Needs |
| - | - | - |
| [Quickstart](https://docs.typesafe.ai/cookbooks/pydantic_ai_quickstart.md) | An agent that uses Jev as its model | TypeSafe key |
| [Banking assistant](https://docs.typesafe.ai/cookbooks/pydantic_ai_banking_assistant.md) | An agent that routes requests with Jev and asks about ambiguous ones | TypeSafe and OpenAI keys |

## DSPy

[DSPy](https://dspy.ai) is a Python framework for building programs that call AI models, with optimizers that tune them on labeled examples. Set the model to `typesafe:jev-latest`, and each `Noul`, `Choice` or `Score` output field of a signature becomes a [Noul, Choice or Score](https://docs.typesafe.ai/primitives) question for Jev.

| Cookbook | What you build | Needs |
| - | - | - |
| [Quickstart](https://docs.typesafe.ai/cookbooks/dspy_quickstart.md) | A DSPy program that uses Jev as its model | TypeSafe key |
| [Question tuning](https://docs.typesafe.ai/cookbooks/question_tuning.md) | Two ways to tune a Jev question against your labels | TypeSafe and OpenAI keys |

## n8n

[n8n](https://n8n.io/) has a verified [TypeSafe AI community node](https://github.com/typesafe-ai/n8n-nodes-typesafe-ai). Its Evaluate operation adds Jev's answers to each item, and its Route operation asks one question and sends each item to the output that matches Jev's answer.

| Cookbook | What you build | Needs |
| - | - | - |
| [Quickstart](https://docs.typesafe.ai/cookbooks/n8n_quickstart.md) | A workflow that asks Jev questions about each message | n8n and a TypeSafe key |
| [Support inbox triage](https://docs.typesafe.ai/cookbooks/n8n_support_triage.md) | A workflow that routes support messages to five teams | n8n and a TypeSafe key |


This documentation is built and hosted on [Mintlify](https://mintlify.com), a developer documentation platform.