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

# Answering from web search, one decision at a time

> Build an assistant that answers questions from web search results, adding one Jev check at a time: whether to search, which results to read, when to stop reading, and when a question has two meanings.

![Seven decisions, shown one at a time on example questions: whether to search at all; whether each result is relevant, a copy, low quality or out of date; whether the question has two meanings; and whether the answer is clear enough to stop reading. The last frame shows where each decision runs in the pipeline: before searching, on each page of results, or at the answer.](https://mintcdn.com/ts-docs/jZ-htcqUIbQ66O7B/demos/web-search-answers-hero-light.gif?s=04b6e15a54749d9ca3a09736dc1b9916)

## The problem

The simplest web search assistant searches, gives the top five results to a model, and returns the model's answer. Ask it "Can a jaguar reach 200 km/h?" and the top five results are all about the cat, so it answers no. The Jaguar F-Type car reaches 300 km/h, so for the car the answer is yes. The same assistant also searches the web to check that 2 + 2 is 4. It trusts a unit-converter site as much as an encyclopedia.

## Why Jev fits

Each of these problems comes down to one question about the user's question or about one result: does this question need a search, does this result answer it, is this result a copy of that one, could this name mean something else. You ask Jev each one as a yes/no (Noul) or pick-one (Choice) question, and get back a probability. Your pipeline reads the probabilities and decides what to search for, which results to read, and when to stop. For the jaguar question, Jev gives a high probability to both the animal and the car meanings, and the pipeline answers once for each.

## Add seven steps

The pipeline asks Jev the questions for the seven steps in four requests: one about the user's question before any search, one that checks each page of five results, one that checks each page for copies, and one for the answer itself.

| Step | What Jev answers | Question type | What the pipeline does | Pattern |
| - | - | - | - | - |
| Decide whether to search | Can this be answered from general knowledge? | Noul | Answers without searching when Jev is confident | [Screen with a Noul first](https://docs.typesafe.ai/patterns/noul-screen.md) |
| Keep relevant results | Does this result help answer the question? | Noul question per result | Keeps the results that help | [Screen with a Noul first](https://docs.typesafe.ai/patterns/noul-screen.md) |
| Collapse duplicates | Is this result a copy of an earlier one? | Noul question per pair | Drops copies | [Collapse duplicates](https://docs.typesafe.ai/patterns/collapse-duplicates.md) |
| Drop low-quality sources | Is this result a low-quality source? | Noul question per result | Drops low-quality results | [Speculative fan-out](https://docs.typesafe.ai/patterns/fan-out.md) |
| Check results are current | How fast can the answer change? Is this result out of date? | Choice question, then Noul question per result | Searches when the answer can change, even if the first step would skip the search, and drops out-of-date results | [Speculative fan-out](https://docs.typesafe.ai/patterns/fan-out.md) |
| Split two meanings | Could the question be about an animal? a vehicle? a place? | Noul question per meaning | Runs the pipeline once for each likely meaning, up to two | [Companion Noul](https://docs.typesafe.ai/patterns/companion-noul.md) |
| Read until settled | The probability of the answer itself | Noul or Choice | Reads another page of five results until the answer is clear or stops changing | [Routing by probability](https://docs.typesafe.ai/patterns/probability-routing.md) |

## Step through one question

Pick a step to see what it changes for "Can a jaguar reach 200 km/h?".

Can a jaguar reach 200 km/h?

The pipeline at this step

<pre />

Recorded jev-1.14.0 answers on search results saved on 26 November 2026.

## Measure each step

We wrote 16 test questions. Three are about names with two meanings. On 26 November 2026 we saved the top 15 search results for each one. The [cookbook](https://docs.typesafe.ai/cookbooks/web_search_answers.md) runs the questions through each version of the pipeline, adding one step at a time. A question with two meanings counts as right only when the pipeline answers both meanings correctly.

| Pipeline | Right answers | Searches | Results read | Requests |
| - | - | - | - | - |
| Top five results | 13 of 16 | 16 | 80 | 16 |
| + decide whether to search | 13 of 16 | 13 | 65 | 32 |
| + keep relevant results | 13 of 16 | 13 | 63 | 45 |
| + collapse duplicates | 13 of 16 | 13 | 63 | 58 |
| + drop low-quality sources | 13 of 16 | 13 | 56 | 57 |
| + check results are current | 13 of 16 | 13 | 55 | 57 |
| + split two meanings | 16 of 16 | 16 | 68 | 67 |
| + read until settled | 16 of 16 | 19 | 74 | 75 |

The first five steps keep every right answer and give the model fewer, better-chosen results: 55 instead of 80. Splitting two meanings fixes the three questions that the top-five pipeline answered for only one meaning. The cost is more requests to Jev.

## Build it

> [card] [Answers from web search](https://docs.typesafe.ai/cookbooks/web_search_answers.md)
>
> The cookbook has the code for every step, run on the 16 questions and their saved search results. It runs without an API key. To use your own search API, edit one function.


This documentation is built and hosted on [Mintlify](https://mintlify.com), a developer documentation platform.