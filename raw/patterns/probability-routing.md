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

# Routing by probability

> Give riskier actions a higher probability threshold. The answer says what to do, and its probability says whether to do it.

Every Jev answer comes with [probabilities](https://docs.typesafe.ai/confidence.md). For each action your code can take, decide how high the probability must be before you take it. Riskier actions get higher thresholds, and an answer below the threshold gets its own outcome, such as asking the user to clarify, instead of counting as a yes. The actions can be anything your code can call: a function in your app, an LLM, or a person.

## Example: acting on voice banking commands

Say you're building a voice banking interface where users manage their account by speaking. Before acting on a command, you want to be reasonably sure what the user asked for, and very sure for the riskier actions.

```mermaid actions={true} theme={null}
%%{init: {"fontFamily": "Inter, sans-serif", "flowchart": {"rankSpacing": 35, "wrappingWidth": 300, "subGraphTitleMargin": {"top": 12, "bottom": 36}}}}%%
flowchart LR
    command["voice banking command"]

    subgraph req["Jev evaluates<br/>the question"]
        intent["<b>Choice:</b> intent"]
    end

    command -- "one request<br/>command + intent<br/>question" --> req
    req -- "one response<br/>intent answer +<br/>probabilities" --> check{"<b>probability high enough?</b><br/>your code"}
    check red_low@-- "below 0.7<br/>or other intent" --> human["send to a support agent"]
    check orange_balance@-- "check_balance<br/>at least 0.7" --> balance["show the balance"]
    check yellow_confirm@-- "approve_transfer<br/>0.7 to 0.9" --> confirm["clarify the request"]
    check green_approve@-- "approve_transfer<br/>above 0.9" --> approve["show transfer details<br/>and require confirmation"]
    %% Branch colours (styles.css): a confidence gradient, red -> orange -> yellow -> green.
    class human neonRed
    class balance neonOrange
    class confirm neonYellow
    class approve neonGreen
    %% Branch edges flow (styles.css pauses this under prefers-reduced-motion).
    red_low@{ animate: true }
    orange_balance@{ animate: true }
    yellow_confirm@{ animate: true }
    green_approve@{ animate: true }
```

### Ask what the user wants to do

Send the user's command with one Choice question. The `other` option catches commands this system doesn't handle. It keeps the example short, but a [companion Noul](https://docs.typesafe.ai/patterns/companion-noul.md#why-an-other-option-falls-short) usually works better as a catch-all.

Try it in the Playground →

Jev's response:

```json theme={null}
{
  "model": "jev-1.14.0",
  "answers": {
    "intent": {
      "type": "choice",
      "choice": "check_balance",
      "confidence": 1.0,
      "probabilities": {
        "check_balance": 1.0,
        "approve_transfer": 0.0,
        "other": 0.0
      }
    }
  },
  "usage": {
    "input_tokens": 343,
    "output_tokens": 41
  }
}
```

### Set a threshold for each action

Compare the probability of the chosen option, `probabilities[choice]`, against the threshold. That number is how likely it is that this option is what the user asked for.

```python theme={null}
action = response.answers["intent"]
likelihood = action.probabilities[action.choice]

# Below 0.7 on any action, the command didn't settle the intent. Route to a human.
if likelihood < 0.7:
    route_to_support_agent(account_id)

elif action.choice == "check_balance":
    # Low stakes. 0.7 is sufficient.
    show_balance(account_id)

elif action.choice == "approve_transfer":
    if likelihood > 0.9:
        # Identifying the intent starts confirmation; it does not approve a transfer.
        show_transfer_for_confirmation(account_id)
    else:
        # Clarify what the user wants before opening the transfer workflow.
        ask_user_to_clarify("Would you like to review the pending transfer?")

else:
    route_to_support_agent(account_id)
```

The thresholds only choose which workflow runs; none of them moves money. A clear transfer request opens a confirmation screen with the amount and recipient, and the transfer runs only after the user confirms them. A less certain one asks the user what they meant first.

The confirmation step matters because a hesitant command can still have a clear intent. With `jev-1.14.0`, "Um, the transfer thing... yeah, go ahead I guess." got 0.99 for `approve_transfer`. That answer says which action the user wants, but not that the user has checked the transfer details.

> [!NOTE]
>
> **Why not `confidence`?** For a Choice question with a fixed number of options, `confidence` is calculated from the top probability, so a threshold on it adds nothing, and the probability is easier to read as risk. If it matters how the other options compare, check their probabilities too. Confidence is more useful for a Score, as in [Routing by confidence](https://docs.typesafe.ai/patterns/confidence-routing.md). Also take a look at [When to act on confidence](https://docs.typesafe.ai/confidence.md#when-to-act-on-confidence).

## Where this pattern is used

### Cookbooks

* [Guardrails for LLMs](https://docs.typesafe.ai/cookbooks/llm_guardrails.md): each hazard's probability is checked against review and action thresholds, and each product sets its own thresholds.
* [Classifying RAG passages](https://docs.typesafe.ai/cookbooks/classifying_rag_passages.md): a threshold on each Noul answer labels a retrieved passage, and the label decides whether the passage is sent to the answering model.
* [Twitch chat filter](https://docs.typesafe.ai/cookbooks/twitch_chat_filter.md): one threshold hides toxic messages and another blurs spoilers.
* [Reading a scanned vaccination record](https://docs.typesafe.ai/cookbooks/reading_scanned_documents.md): each check on a dose has its own cutoff, and a dose that falls below one goes to a person.
* [Answers from web search](https://docs.typesafe.ai/cookbooks/web_search_answers.md): the pipeline skips the search only when the probability is 0.9 or higher, and it reads another page of results until the answer's probability is high or stops moving.
* [Simple memory system](https://docs.typesafe.ai/cookbooks/basic_memory.md): a Noul question asks whether a request and its answer are worth remembering, and the wrapper saves them when the probability reaches a threshold.
* [Banking assistant](https://docs.typesafe.ai/cookbooks/pydantic_ai_banking_assistant.md): the app acts on Jev's route when its probability is 0.8 or more, and asks the customer to choose among the likeliest routes when it is lower.
* [Pydantic AI quickstart](https://docs.typesafe.ai/cookbooks/pydantic_ai_quickstart.md): a message goes to the fraud team when the probability of fraud is 0.3 or more, and to its topic's queue otherwise.
* [n8n quickstart](https://docs.typesafe.ai/cookbooks/n8n_quickstart.md): an If node sends a message to the fraud team when the probability that the customer reports fraud is 0.3 or more.
* [Support inbox triage](https://docs.typesafe.ai/cookbooks/n8n_support_triage.md): a held message goes to urgent review when the probability that the customer's money or account is at risk is 0.7 or more.

### Made with Jev demos

* [Web search answers](https://docs.typesafe.ai/demos/web-search-answers.md): the probability of the answer decides whether the pipeline reads another page of results.


This documentation is built and hosted on [Mintlify](https://mintlify.com), a developer documentation platform.