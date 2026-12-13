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

# Speculative fan-out

> Send many questions in a single request, including speculative ones, and let your code decide what's relevant.

Because Jev answers many questions in a single API call, we recommend putting all of the questions your system needs in a single request, and then using code to decide what is relevant after the fact. All questions are evaluated in parallel, so adding more questions usually has little effect on response time. The [parallel questions cookbook](https://docs.typesafe.ai/cookbooks/parallel_questions.md) compares the cost and speed of one request that asks 13 questions with 13 requests that ask one question each.

## Example: triaging support tickets

Let's imagine you are building a support system that needs to triage support tickets. You need to classify the ticket into a category. If it's a bug report, you also need to determine the severity of the bug.

Instead of asking for the category first and then the severity in a follow-up call, you can ask for both at the same time. If the ticket is not a bug report, you simply ignore the results of the bug severity question.

```mermaid actions={true} theme={null}
%%{init: {"fontFamily": "Inter, sans-serif", "flowchart": {"rankSpacing": 35, "wrappingWidth": 300, "subGraphTitleMargin": {"top": 8, "bottom": 60}}}}%%
flowchart LR
    t["support ticket"]

    subgraph req["Jev evaluates each question<br/>against the ticket in parallel"]
        direction TB
        c["<b>Choice:</b> category"]
        b["<b>Score:</b> bug severity"]
        r["<b>Noul:</b> reproducible steps?"]
        f["<b>Noul:</b> refund requested?"]
        s["<b>Score:</b> frustration"]
        %% invisible links: without an edge these share a rank and sit side by side
        c ~~~ b ~~~ r ~~~ f ~~~ s
    end

    t -- "one request<br/>ticket + 5 questions" --> req
    req -- "one response: 5 answers<br/>decisions + probabilities" --> route{"<b>filter, combine, and route</b><br/>in your code"}
    route blue_bug@-- "bug_report" --> eng["read severity + repro steps<br/>escalate or backlog"]
    route orange_bill@-- "billing" --> bill["refund requested<br/>send to billing"]
    route purple_feat@-- "feature_request" --> feat["log it<br/>sent to devs"]
    %% Branch colours (styles.css): node classes and green_/blue_/purple_/orange_ edge ids.
    class eng neonBlue
    class bill neonOrange
    class feat neonPurple
    %% Branch edges flow (styles.css pauses this under prefers-reduced-motion).
    blue_bug@{ animate: true }
    orange_bill@{ animate: true }
    purple_feat@{ animate: true }
```

### Ask every question in one request

Send the ticket with every question your code might need: the category, plus questions that only matter for some categories.

Try it in the Playground →

> [!NOTE]
>
> **Speculative questions:** `bug_severity` and `has_reproducible_steps` only matter if the ticket is a bug report. `refund_requested` only matters for billing. We include all upfront because additional questions usually have little effect on response time. If the ticket turns out to be a feature request, the bug severity result will be irrelevant, in which case your code path simply ignores it.

### Route in your code

Your code decides what is relevant based on the classification result:

```python title="triage.py" theme={null}
category = response.answers["category"]
bug_severity = response.answers["bug_severity"]
bug_repro = response.answers["has_reproducible_steps"]
refund = response.answers["refund_requested"]
frustration = response.answers["frustration"]

if category.choice == "bug_report":
    if bug_severity.score > 1.5 and bug_repro.noul > 0.6:
        escalate_to_engineering(ticket_id, severity="high")
    else:
        add_to_bug_backlog(ticket_id)

elif category.choice == "billing":
    if refund.noul > 0.7:
        route_to_billing_with_flag(ticket_id, refund_likely=True)
    else:
        route_to_billing(ticket_id)

elif category.choice == "feature_request":
    log_feature_request(ticket_id)

# Frustration is useful regardless of category
if frustration.score > 1.5:
    flag_for_priority_response(ticket_id)
```

Everything needed for the full decision tree comes from one call. Speculative questions are ignored when irrelevant and save a round trip when they are not.

## Where this pattern is used

### Cookbooks

* [Function calling](https://docs.typesafe.ai/cookbooks/function_calling.md): one request asks which function to call and asks for the arguments of every function, and the code reads only the answers for the function that was picked.
* [Skill suggestion](https://docs.typesafe.ai/cookbooks/skill_suggestion.md): one request ranks the skills and also asks whether the user's turn needs a skill at all, and the code ignores the ranking when it doesn't.
* [Verifying LLM answers against their source](https://docs.typesafe.ai/cookbooks/verify_llm_outputs.md): asks three Noul questions in one request, and the answer to one of them decides which of the other two the code reads.
* [Date extraction](https://docs.typesafe.ai/cookbooks/date_extraction_cookbook.md): asks for the parts of a date that names a month and the parts of a date written relative to today, and reads only the parts that the date in the document uses.
* [Structure recovery](https://docs.typesafe.ai/cookbooks/autoformat.md): asks the follow-up questions for every type of block in plain text to reconstruct markdown formatting, such as the level of a heading, in the same request that asks for each block's type.
* [Answers from web search](https://docs.typesafe.ai/cookbooks/web_search_answers.md): the question that asks whether a search result is a low-quality source goes in the request that already checks each result for relevance, so the step adds no requests.
* [Shopping cart](https://docs.typesafe.ai/cookbooks/cart_from_primitives.md): one request asks a Choice question for every known field of an item the customer ordered.

### Made with Jev demos

* [Smart home assistant](https://docs.typesafe.ai/demos/smart-home.md): sends every question it might need about a user request in one API call.
* [Generative UI](https://docs.typesafe.ai/demos/generative-ui.md): the form field questions go in the same request as the questions that pick the components, and the app uses a field's answer only when its component is on screen.
* [Web search answers](https://docs.typesafe.ai/demos/web-search-answers.md): the low-quality and out-of-date questions go in the request that already checks each page of results.


This documentation is built and hosted on [Mintlify](https://mintlify.com), a developer documentation platform.