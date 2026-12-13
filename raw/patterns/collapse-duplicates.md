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

# Collapse duplicates

> For each pair of items, ask one Noul question: is the later item a copy of the earlier one? Drop the copies before the next step reads them.

Search results, feeds and scraped pages contain copies. The same page can come back under two addresses, a news story can come back from the outlet that wrote it and from every site that republished it, and a press release can turn up on ten sites with ten different footers. A copy gives the next step nothing new. If that step counts or weighs its sources, it counts the same source twice.

Code can catch exact copies: two addresses that match once you strip tracking parameters (such as `?utm_source=newsletter`), or two texts that match byte for byte. Code would miss a republished story with a credit line added, or a page with a new headline. For those, ask Jev one Noul question per pair: is the later item a copy of the earlier one? All the pairs go in one request. Your code then goes through the items in order and keeps each one unless it is a copy of an item it has already kept.

```mermaid actions={true} theme={null}
%%{init: {"fontFamily": "Inter, sans-serif", "flowchart": {"rankSpacing": 35, "wrappingWidth": 300, "subGraphTitleMargin": {"top": 12, "bottom": 36}}}}%%
flowchart LR
    results["search results<br/>in rank order"]

    subgraph req["Jev evaluates questions<br/>in parallel"]
        direction TB
        p2["<b>Noul:</b> is r2 a copy of r1?"]
        p3["<b>Noul:</b> is r3 a copy of r1? of r2?"]
        p4["<b>Noul:</b> is r4 a copy of r1? of r2? of r3?"]
        %% Invisible links stack the questions; they are answered in parallel.
        p2 ~~~ p3 ~~~ p4
    end

    results -- "one request<br/>results + one question per pair" --> req
    req -- "one response<br/>P(copy) for each pair" --> check{"<b>walk the results<br/>in rank order</b><br/>your code"}
    check green_keep@-- "not a copy of<br/>any result kept so far" --> keep["keep"]
    check purple_drop@-- "a copy of a kept<br/>result, above 0.7" --> drop["drop it"]
    %% Branch colours (styles.css): node classes and green_/purple_ edge ids.
    class keep neonGreen
    class drop neonPurple
    %% Branch edges flow (styles.css pauses this under prefers-reduced-motion).
    green_keep@{ animate: true }
    purple_drop@{ animate: true }
```

## Example: collapsing news search results

Say a search for a road closure returns four results. Two are copies of the first: a second paper republished the story with a credit line, and a newsletter link brought back the same page with a tracking parameter on its address. The remaining result is a separate report of the same closure, written by a third paper.

### Ask about every pair

The state holds the results under ids that follow their rank, `r1` to `r4`, and each question names one pair. The `false` criterion says what doesn't count as a copy: two pages that agree on the facts. Pages that agree are separate evidence for the same facts, so both stay.

Try it in the Playground →

Jev's response:

```json theme={null}
{
  "model": "jev-1.14.0",
  "answers": {
    "r2_copies_r1": {
      "type": "noul",
      "noul": 0.96
    },
    "r3_copies_r1": {
      "type": "noul",
      "noul": 0.08
    },
    "r3_copies_r2": {
      "type": "noul",
      "noul": 0.05
    },
    "r4_copies_r1": {
      "type": "noul",
      "noul": 0.98
    },
    "r4_copies_r2": {
      "type": "noul",
      "noul": 0.47
    },
    "r4_copies_r3": {
      "type": "noul",
      "noul": 0.02
    }
  },
  "usage": {
    "input_tokens": 1202,
    "output_tokens": 136
  }
}
```

The republished story, `r2`, reads 0.96 against the original. The copy with the tracking parameter, `r4`, reads 0.98 against the original. The third paper's report, `r3`, reads 0.08 against `r1` and 0.05 against `r2`: it covers the same closure in its own words, so it isn't a copy.

### Keep the first of each set of copies

Go through the results in rank order. For each result, read the answers to its copy questions against the results already kept, and drop the result if any of those answers is 0.7 or more. In each set of copies, the highest-ranked result stays.

```python title="collapse.py" theme={null}
from typesafe_sdk import Noul, NoulCriteria

DUPLICATE = 0.7


def copy_question(new_id, earlier_id):
    return Noul(
        instructions=f"`results.{new_id}` is a copy of `results.{earlier_id}`",
        criteria=NoulCriteria(
            true="The same page or article: the same text at another address, a mirror, "
            "a republished copy, or a page that repeats the other almost word for word",
            false="Different pages, even if they agree on the facts or cover the same event",
        ),
    )


def collapse(results):
    """results maps rank ids to results, in rank order. Returns the ids to keep."""
    ids = list(results)
    questions = {
        f"{new}_copies_{earlier}": copy_question(new, earlier)
        for i, new in enumerate(ids)
        for earlier in ids[:i]
    }
    answers = client.system_one(state={"results": results}, questions=questions).answers

    kept = []
    for new in ids:
        if not any(answers[f"{new}_copies_{earlier}"].noul >= DUPLICATE for earlier in kept):
            kept.append(new)
    return kept
```

For the four results above, `collapse` returns `["r1", "r3"]`. The request also asks whether `r4` is a copy of `r2`. That answer is 0.47, but the code never reads it, because `r2` was already dropped when the code reached `r4`. Asking about every pair up front, including pairs the code might not need, means you don't wait for one answer before asking the next question. That is [speculative fan-out](https://docs.typesafe.ai/patterns/fan-out.md).

## When to collapse with Jev

* **Code first.** Strip tracking parameters from the addresses and compare them, and compare a hash of each text. Send Jev only the items that are left. In the example, code could have caught `r4`.
* **Copies, not agreement.** The `false` criterion keeps pages that report the same facts in their own words. To group items by the event they cover instead, ask a different question, such as "`results.r3` is about the same event as `results.r1`", and keep every item in its group.
* **The number of pairs grows fast.** Ten items make 45 pairs, and 20 make 190. Every question counts against the request's [context length](https://docs.typesafe.ai/models.md#context-length). With questions the length of the ones above, about 25 short items, such as search result snippets, fit in one request. When items arrive in batches, such as pages of search results, send one request per batch that asks about each new item against the items kept so far.
* **For a larger set, let code choose the pairs.** Code can pick the pairs that might be copies, such as items with similar titles or nearby embeddings. Jev then judges only those pairs.

## Where this pattern is used

### Cookbooks

* [Answers from web search](https://docs.typesafe.ai/cookbooks/web_search_answers.md): each page of search results is checked against the results kept from earlier pages, so a page that reappears under a second address is read once.

### Made with Jev demos

* [Web search answers](https://docs.typesafe.ai/demos/web-search-answers.md): a Noul question per pair of results drops a result that copies one the pipeline already kept.

## Other ways to collapse duplicates

* **Keep the copy's address.** Instead of dropping a copy, attach its address to the result it copies, so a reader can open whichever one loads.
* **Records.** The same question, asked once per pair, works for records that might be the same person or product. The [Noul](https://docs.typesafe.ai/primitives/noul.md#structured-instructions) page checks a new resume against candidate records this way, and the [entity alignment cookbook](https://docs.typesafe.ai/cookbooks/entity_alignment.md) matches records across two databases.


This documentation is built and hosted on [Mintlify](https://mintlify.com), a developer documentation platform.