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

# n8n quickstart

> Ask Jev questions from an n8n workflow and send each message to a team based on the answers.

In [n8n](https://n8n.io/) you build a workflow by connecting nodes on a canvas. You start
with a trigger, such as a new email or a form submission, and add a node for each step
that follows.

Often you need to act on what someone wrote. To handle a support message, you might need
to know:

* what the message is about
* whether it reports a problem
* how soon someone needs to act

An LLM node can answer each of these, but its answer is text. You have to parse it before
the next node can use it, and it doesn't say how sure it is. Jev returns each answer as a
field the next node can read directly, with a probability or confidence attached.

The [TypeSafe AI node](https://github.com/typesafe-ai/n8n-nodes-typesafe-ai) asks Jev
questions about the data passing through a workflow. It's a community node built by
TypeSafe and verified by n8n. Its **Evaluate** operation adds Jev's answers to each item,
which is n8n's name for one record moving through the workflow.

The node can ask any of the three System One question types:

| Question type | Answer added to the item |
| - | - |
| Choice | The option Jev picked, and its confidence |
| Score | A number on your scale of levels, and its confidence |
| Noul (Yes/No) | The probability that the answer is yes, from 0 to 1 |

Here we build a workflow that reads one message sent to a bank's support team and decides
where it goes. One TypeSafe AI node asks three questions, one of each type. They ask what
the message is about, whether the customer reports fraud, and how soon the bank needs to
act. An If node then reads the fraud probability and sends the message either to the
fraud team or to a queue for its topic. At the end you have a workflow you can run on
your own messages, with one node to edit when you want to ask your own questions.

![The quickstart workflow, with a manual trigger, a Message node, a TypeSafe AI node
called Triage, an If node called Fraud?, and two endings called Fraud team and Topic
queue](https://mintcdn.com/ts-docs/_fnSRRmZfI-lu3Ot/cookbooks/n8n_quickstart/quickstart-canvas.png?fit=max\&auto=format\&n=_fnSRRmZfI-lu3Ot\&q=85\&s=373fb7617c848969e1f642c1ac1005b1)

## Setup

You need n8n Cloud or a self-hosted n8n instance, version 2.40 or later, including 3.x,
with an owner or admin account. The steps use the labels in n8n 3.x. On 2.x, **Import
JSON** is **Import from File**, and **Execute** is **Execute workflow**.

1. **Install the node.** Open the nodes panel on a workflow canvas, search for `TypeSafe`,
   and install **TypeSafe AI** from the **More from the community** section. The n8n
   [install guide](https://docs.n8n.io/integrations/community-nodes/installation-and-management/install-verified-community-nodes/)
   has the details. The package is `@typesafe-ai/n8n-nodes-typesafe-ai`, version 0.10.0
   when this page was written.
2. **Add a credential.** Create an API key in the
   [TypeSafe console](https://console.typesafe.ai/keys). In n8n, add a **TypeSafe AI API**
   credential and paste the key into **API Key**. n8n checks the key when you save it.
3. **Import the workflow.** Download
   [`quickstart.json`](https://github.com/typesafe-ai/typesafe-public-examples/blob/pub-20261203-aea37a/integrations/n8n/quickstart/quickstart.json)
   from the TypeSafe public examples. In n8n, open a new workflow, open its **...** menu,
   choose **Import JSON**, and select the file. Then open the **Triage** node and select
   your credential.

The outputs below came from `jev-1.14.0` on 2026-10-30. Jev's probabilities can shift by
a few hundredths from one run to the next.

## Read the workflow node by node

The first node, **When clicking 'Execute workflow'**, is a Manual Trigger. It starts the
run when you select **Execute**. The **Message** node is an Edit Fields node that sets
one field, `message`, to the customer's text:

> My card got declined at the supermarket just now, but there's plenty of money in my
> account.

The **Triage** node is the TypeSafe AI node, with these settings:

| Setting | Value |
| - | - |
| Operation | Evaluate |
| Model | By ID: `jev-1.14.0` |
| State Format | Text |
| State | `{{ $json.message }}` |
| Questions Format | Using Fields Below |

The state is the text Jev answers the questions about. Here it's the message from the
previous node.

Values in double braces are n8n expressions, which n8n fills in when the node runs. If you
build the workflow by hand, switch a field to **Expression** before you type one. Inside an
expression, `$json` is the item coming into the node.

Below the settings are three questions. Each has an **ID**, which is the key its answer
comes back under, and **Instructions**, which is the question itself. The ID is not sent
to Jev.

| ID | Question Type | Instructions | Options, levels, or meanings |
| - | - | - | - |
| `topic` | Choice | What is the message about? | `cards`: Debit and credit cards: lost, stolen, blocked, declined, or new. `payments`: Transfers, direct debits, and payments in or out. `account`: Logging in, personal details, statements, and account settings. |
| `fraud` | Noul (Yes/No) | Does the customer report that someone else used their account or card? | True Means: The customer says someone else used their account or card. False Means: The customer does not report use by someone else. |
| `urgency` | Score | How soon does the bank need to act? | Level 0: It can wait a few days. Level 1: It should be handled today. Level 2: Money is at risk until someone acts. |

Jev judges the state against the text in the last column: each option's **Description**,
the **True Means** and **False Means** fields, and the text of each score level. Each one
should say when that option, answer, or level is the right one. Score levels go from
lowest to highest. The [primitives](https://docs.typesafe.ai/primitives) pages explain how to write each kind of
question.

![The Triage node's panel, with the input message on the left, the Evaluate settings in
the middle, and the answers on the right](https://mintcdn.com/ts-docs/_fnSRRmZfI-lu3Ot/cookbooks/n8n_quickstart/quickstart-triage-output-json.png?fit=max\&auto=format\&n=_fnSRRmZfI-lu3Ot\&q=85\&s=78cb151aa8dc0ae68f36c6f8ffb72aa5)

## Run it and read the answers

Select **Execute**. The node sends one request to Jev with the state and all three
questions, and adds the answers to the item:

```json theme={null}
{
  "message": "My card got declined at the supermarket just now, but there's plenty of money in my account.",
  "answers": {
    "topic": { "choice": "cards", "confidence": 0.98 },
    "fraud": { "noul": 0.03 },
    "urgency": { "score": 1.04, "confidence": 0.82 }
  }
}
```

Each answer sits under its question's ID, so a later node reads it as
`{{ $json.answers.topic.choice }}` or `{{ $json.answers.fraud.noul }}`. For this message,
the answers are:

* For `topic`, a Choice, Jev picked `cards` with a confidence of 0.98.
* For `fraud`, a Noul, Jev put the probability of yes at 0.03, so the customer is very
  unlikely to be reporting fraud. A Noul has no separate confidence.
* For `urgency`, a Score, the value is 1.04, which is closest to level 1, "It should be
  handled today". The score is the average of levels 0, 1, and 2, weighted by Jev's
  probability for each, so it can land between two levels. Its confidence is 0.82.

The node also adds a `model` field next to `answers`, naming the model that answered.

The node's **Simplify** option is on by default. With it on, each answer has only its
value, plus a confidence for a Choice or Score question. Turn it off to also get the
request's token `usage` and a `probabilities` field with Jev's probability for every
option of a Choice or every level of a Score. You need `probabilities` when each option
has its own threshold, which is the lowest probability at which the workflow acts on that
option. [Routing by probability](https://docs.typesafe.ai/patterns/probability-routing.md) works that way.

## Act on the fraud probability

Jev's answer for `fraud` is a probability, so the workflow needs a threshold, which is
the lowest probability at which it treats a message as fraud. The **Fraud?** node is an
If node with one condition:

```text theme={null}
{{ $json.answers.fraud.noul }}  is greater than or equal to  0.3
```

Its true output goes to an Edit Fields node called **Fraud team** and its false output
to one called **Topic queue**, which sets `queue` to `{{ $json.answers.topic.choice }}`.
In your own workflow, each of those two nodes would be one that passes the message on,
such as a Slack, email, or ticketing node.

The workflow uses only `fraud` and `topic` to decide where the message goes. We ask the
`urgency` question to show a Score answer. In your own workflow, ask only the questions
whose answers a later node reads, such as an urgency score that sets a ticket's priority.

Change the text in the **Message** node to this and run again:

> There are three payments on my card from shops in another city this morning. I haven't
> left the house all week.

```json theme={null}
"answers": {
  "topic": { "choice": "payments", "confidence": 0.53 },
  "fraud": { "noul": 0.37 },
  "urgency": { "score": 1.92, "confidence": 0.88 }
}
```

The question asks whether the customer says someone else used their card. This customer
never says so, though the message implies it, and `fraud` is 0.37, which is above the 0.3
threshold and well under 0.5. With a threshold of 0.3, the message goes to the fraud
team. With 0.5, it would go to the payments queue, because `topic` is `payments`. The
bank loses more by missing a fraud report than by checking a payment that turns out to be
fine, so we use the lower threshold here. Sending a message down a path when a
probability reaches a threshold is the routing by probability pattern.

A customer who doesn't recognize a payment, but gives no sign that someone else made it,
can stay below the threshold. This message goes to the payments queue:

> There's a 45.99 payment to NTFLX DIGITAL on my statement that I don't recognise. Can you
> check what it is?

```json theme={null}
"answers": {
  "topic": { "choice": "payments", "confidence": 0.94 },
  "fraud": { "noul": 0.11 },
  "urgency": { "score": 1.2, "confidence": 0.34 }
}
```

For a Noul, start with two thresholds, 0.7 for yes and 0.3 for no, and treat anything
between them as unsure. The [n8n support inbox triage](https://docs.typesafe.ai/cookbooks/n8n_support_triage.md)
cookbook's risk check works that way. Here the fraud team should see an unsure message as
well, so the workflow needs only the 0.3 threshold.

Raise the threshold when a wrong yes costs more than a wrong no, and lower it when a
wrong no costs more. To choose a threshold, run your own messages through the workflow
and compare Jev's probabilities with the answers you expect. When you need more than two
outcomes, use the node's Route operation with a Choice question instead. It gives the
node one output per option, and its Fallback output can take the messages where Jev's
confidence is below a threshold you set.

## Pass the questions as JSON

The node builds one request to Jev from its fields. For the three questions above, the
request's `questions` object is:

```json theme={null}
{
  "topic": {
    "type": "choice",
    "instructions": "What is the message about?",
    "criteria": {
      "cards": "Debit and credit cards: lost, stolen, blocked, declined, or new.",
      "payments": "Transfers, direct debits, and payments in or out.",
      "account": "Logging in, personal details, statements, and account settings."
    }
  },
  "fraud": {
    "type": "noul",
    "instructions": "Does the customer report that someone else used their account or card?",
    "criteria": {
      "true": "The customer says someone else used their account or card.",
      "false": "The customer does not report use by someone else."
    }
  },
  "urgency": {
    "type": "score",
    "instructions": "How soon does the bank need to act?",
    "criteria": [
      "It can wait a few days.",
      "It should be handled today.",
      "Money is at risk until someone acts."
    ]
  }
}
```

Set **Questions Format** to **Using Raw JSON** and the node takes a `questions` object in
this same shape, so an earlier node in the workflow can build the questions from data. The
state still goes in the **State** field. The [API reference](https://docs.typesafe.ai/api) documents the request
shape.

## Next steps

* [n8n support inbox triage](https://docs.typesafe.ai/cookbooks/n8n_support_triage.md): send 50 support messages to
  five teams with the Route operation, hold the ones Jev isn't sure about for a person,
  and choose the confidence threshold from the results.


This documentation is built and hosted on [Mintlify](https://mintlify.com), a developer documentation platform.