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

# DSPy quickstart

> Build a DSPy program that uses Jev as its model. Jev answers each output field of a signature as a question, with a probability you can act on in code.

Here we build a small [DSPy](https://dspy.ai) program whose model is Jev. DSPy is a Python
framework for building programs that call AI models. You describe each call as a signature:
its typed inputs and outputs, and a description of the task. DSPy builds the request to
the model from the signature.

DSPy [supports Jev](https://dspy.ai/current/tutorials/jev_decisions/) as a model, and has
three output field types that Jev answers with probabilities. Each output field of a
signature becomes one System One question:

| DSPy output field type | System One question | Answer |
| - | - | - |
| `Noul` (or `bool`) | Noul | `True` or `False`, and the probability of yes |
| `Choice[(value, description), ...]` (or `Literal`) | Choice | the likeliest option, with a probability for every option |
| `Score[level, level, ...]`, levels from lowest to highest | Score | a number on the scale of levels, with a probability for every level |

Jev answers all the fields in one request. For a Choice or Score, it also
returns a confidence score from 0 to 1: 1 when all the probability is on one answer, and 0
when the probability is spread evenly.

The program reads a message sent to a bank's support chat and asks one question of each
type: whether the customer asks for a refund, what the message is about, and how upset the
customer is. Then we give the refund question criteria that say what counts as yes, and
its answer to one message changes.

## Setup

> [card] [Run in Colab](https://colab.research.google.com/github/typesafe-ai/typesafe-public-examples/blob/pub-20261203-033bf1/integrations/dspy/quickstart/dspy_quickstart.ipynb)
>
> Runs as published without an API key.

> [card] [Python file](https://github.com/typesafe-ai/typesafe-public-examples/blob/pub-20261203-033bf1/integrations/dspy/quickstart/dspy_quickstart.py)
>
> This page as one .py file, to run locally.

> [card] [Open in playground](https://console.typesafe.ai/playground#share/N4IgJg9gxgrgtgUwHYBcAqCAeKQC4AEIwAOiAJZIDOKATjFCmRFaQaQIL6KWUCGA5gnwoAFrxT5e+WNQiIa+SsgkoIk-ACNeSANYBySopgAHYxBoSoYlADpSAGnykKxmCgD6AMzIIANmEpWJxAARht8AANuPkEI-AAKahoASgI0ESEZVXkDLgQeAQQ7EEdnJFcUQLx8EhBowqDSAEl8JAQEMGE1KG0oP3VXGiteJXwWuF4wItIAXxmSwmMaOWNKjGxqomdKdxoETxgkMCDaiiT6RmYqthAAEQh84QzpGFl5SUodfE9zdT2Do4AfgcwRQAE9jAhGiAkBAYL4QaQoDQyCgECjeCdSLQYFDqrUAO7WaHpTKvbLo-AE7SVLjMBBgzS8KA6RwUKC+GBgCj8TSMnpIPq+Hn4X57ABu6MoIqkg2GSmKpRAWF4cGMvnyQQA2qQAMLafBkaS9fqiMiGOViJTAhakAASEAJ+EgY3wEqlQiktG0fAYTCQooDcEZzKgcNQNoAujMlZ5eL4lFiQETxCTnlk5JSRjpDLwNHCJJRM2akLy-EpHJR6CIPn99odOqIGZI9opGL5fFTeKiRT8aIrgiq1RrrvgdSAAOoiRnmpB6CTBt31o6KESOkUULiM6jiBCICOIkAtNodLrGwX9L00H2eSnjSbTEDRuZK1TGMhQJNnHF+q7QqfiIahhNnkBSCJI+ZuDar4QniNxWBAH54kqyKouiZCYviSK8DQYDuMYvBgvuKDQpwPS4fgBFEcoBBTByFAdI47oWIx0hiDQgiNgSSGOL8sISHsYb8EgZAAF4dAO2LXlQt40KRTK6MI0mULJBBKEcIr0o4ApCppbS8Qo9JPIBVpzhIOEopKYCSSA-wNvJdlHAQ2a9r8WmioZbTGRIpnzi2lkSbMMbBCYSgkVh5BUD+lwsNU9qOvgoUIBI5pPGSbzotBoKwdClBhnsh6oWiGLanq8ZwM5rQIG416dgAjri1D+jZ7BILCYIdAQhxiKYjIaG4lEQMKaItaWNBgl1xhhR5zp7to3KlsUz4LCAvDvgAalK-qbOKIQgDMQA)
>
> Edit one request and run it live. Needs a TypeSafe account.

To run it on your own machine instead:

```bash theme={null}
pip install 'dspy==3.5.0' ipython 'cooksafe>=0.4.0,<0.5.0'
```

With uv, `uv run dspy_quickstart.py` installs the dependencies for you.

The three field types are in `dspy.experimental` and can change between DSPy releases, so
the command above installs DSPy 3.5.0 and no other version.

The code replays saved answers, so it runs as published without an API key. To change a
request, set `TYPESAFE_API_KEY`; in Colab, add it in the Secrets panel.

The numbers below came from `jev-1.14.0` on 2026-11-13.

```python expandable theme={null}
import json
import os
import urllib.request
from pathlib import Path

import dspy
from cooksafe import JsonCache
from dspy.experimental import Choice, Noul, Score
from dspy.lm15 import Message, Response, TypeSafeLM, Usage

# The keys this cookbook uses. In Colab, keys saved in the Secrets panel are copied in here.
KEYS = ["TYPESAFE_API_KEY"]
try:
    from google.colab import userdata
except ImportError:  # not in Colab
    userdata = None
for key in KEYS:
    if userdata is not None and key not in os.environ:
        try:
            os.environ[key] = userdata.get(key)
        except (userdata.SecretNotFoundError, userdata.NotebookAccessError):
            pass  # not saved, or this notebook may not read it

TYPESAFE_MODEL = "jev-1.14.0"  # the model that produced this page's numbers; "jev-latest" needs a live run
HERE = Path(__file__).resolve().parent if "__file__" in globals() else Path.cwd()
EXAMPLES = (
    "https://raw.githubusercontent.com/typesafe-ai/typesafe-public-examples/pub-20261203-033bf1/"
    "integrations/dspy/quickstart"
)


def download(name: str) -> Path:
    """Fetch one of this cookbook's files from typesafe-public-examples unless it is on disk."""
    path = HERE / name
    if not path.exists():
        urllib.request.urlretrieve(f"{EXAMPLES}/{name}", path)
    return path


CACHE = HERE / "dspy_quickstart_cache.json"
# True fills CACHE with the published answers, so the run makes no requests. To run
# live, set it to False and delete CACHE; a CACHE already on disk is never overwritten.
DOWNLOAD_CACHE = True
if DOWNLOAD_CACHE:
    download(CACHE.name)
json_cache = JsonCache(CACHE)
```

In your own program, the model is one line: `jev = dspy.LM("typesafe:jev-latest")`, which
reads your key from `TYPESAFE_API_KEY`. This page passes `dspy.LM` an engine as well,
`CachedJev`, so that it runs without a key: the engine saves each of Jev's answers in
`CACHE` and returns the saved answer when the same request comes up again.

```python expandable theme={null}
class CachedJev:
    """Sends DSPy's requests to Jev and saves each answer in CACHE."""

    supports_decision_requests = True  # DSPy sends Jev questions, not a chat prompt

    def __init__(self):
        # with no key, the script can still replay the answers in CACHE
        self.jev = TypeSafeLM(api_key=os.environ.get("TYPESAFE_API_KEY", "cache-only"))
        self.sent = []  # the state and the questions of every request, as Jev receives them

    def complete(self, request):
        sent = json.loads(self.jev.build_request(request, stream=False).body)
        self.sent.append({"state": sent["state"], "questions": sent["questions"]})

        @json_cache
        def ask_jev(state: dict, questions: list, model: str) -> dict:
            """Send the request to Jev and return its answers as plain JSON."""
            return self.jev.complete(request).provider_data["typesafe"]["answers"]

        answers = ask_jev(sent["state"], sent["questions"], model=sent["model"])
        return Response(
            id=None,
            model=sent["model"],
            message=Message.assistant(""),
            finish_reason="stop",
            usage=Usage(),
            provider_data={"typesafe": {"answers": answers}},  # where DSPy reads the answers
        )


engine = CachedJev()
# CachedJev already saves every answer, so DSPy's own disk cache is turned off
jev = dspy.LM(f"typesafe:{TYPESAFE_MODEL}", engine=engine, cache=False)
dspy.configure(lm=jev)
```

With Jev as the model, every output field of a signature must be a `Noul` or `bool`, a
`Choice` or `Literal`, or a `Score`. Jev doesn't write text, so a `str` output field
raises an error.

## Write the questions as a signature

DSPy builds the Jev request from the signature and from the inputs you pass when you run
it. This is where each part ends up:

| DSPy | Goes into the Jev request as |
| - | - |
| the signature docstring | `state.instructions` |
| the input fields and their values | `state.input_fields` and `state.inputs` |
| each output field | one question, whose type comes from the field type |
| the output field's `desc` | the question's `instructions` |
| the descriptions in `Noul[...]`, `Choice[...]`, or `Score[...]` | the question's `criteria` |

The docstring and the inputs go into the [state](https://docs.typesafe.ai/concepts/state.md), which every question
reads, so put the task and supporting facts the questions need there. Keep each output
field's `desc` to the question itself.

```python theme={null}
Topic = Choice[
    ("card_payment", "A card payment: declined, reverted, charged twice, or not recognized."),
    ("transfer", "A bank transfer: sending one, canceling one, or one that hasn't arrived."),
    ("refund", "A refund: asking for one, or one that hasn't arrived."),
]

Upset = Score[
    "Calm: a neutral question.",
    "Annoyed: unhappy but polite.",
    "Angry: upset or demanding.",
]


class SupportMessage(dspy.Signature):
    """A message that a customer sent to a bank's support chat."""

    message: str = dspy.InputField(desc="The customer's message.")
    is_refund: Noul = dspy.OutputField(desc="Does the customer ask for a refund?")
    topic: Topic = dspy.OutputField(desc="What is the message about?")
    upset: Upset = dspy.OutputField(desc="How upset is the customer?")
```

The `is_refund` field is a Noul question with no criteria yet. The `topic` field is a
Choice question with three options, each with a description. The `upset` field is a Score
question with three levels, numbered 0, 1, and 2 from lowest to highest.

## Run the predictor

Pass the signature to `dspy.Predict` to get a predictor: an object you call like a
function to run the signature. Call it with the input fields as keyword arguments. Each
call sends one request to Jev.

```python theme={null}
read_message = dspy.Predict(SupportMessage)

result = read_message(message="I think there is a mistake. I am being charged twice.")
print(f"is_refund: {result.is_refund.value} (probability {result.is_refund.probability})")
print(f"topic: {result.topic.model_dump_json()}")
print(f"upset: {result.upset.model_dump_json()}")
```

```
is_refund: False (probability 0.18)
topic: {"confidence":1.0,"value":"card_payment","probabilities":{"card_payment":1.0,"transfer":0.0,"refund":0.0}}
upset: {"confidence":0.52,"value":0.68,"probabilities":{"0":0.32,"1":0.68,"2":0.0},"level":1}
```

Each output field comes back as an object. Your code reads its `value`, and the object
also holds Jev's probabilities. A `bool` or `Literal` field would return the plain value
only.

* For a Noul, `probability` is Jev's probability of yes. The `value` is `True` when that
  probability is at or above the threshold, which is 0.5 by default. Jev returns no
  confidence score for a Noul: the probability is its answer. DSPy's `Noul`
  object still has a `confidence`, which DSPy works out itself: how far the probability
  is from the threshold, scaled to run from 0 to 1.
* For a Choice, `value` is the option with the highest probability, and `probabilities`
  has Jev's probability for every option. The `confidence` is Jev's confidence score.
* For a Score, `value` is a number on the scale of levels, and it can fall between two
  levels. Here `upset` is 0.68: the average of the level numbers (0, 1, and 2),
  weighted by their `probabilities`. The `level` is the level the value falls in.
  DSPy's default boundaries between levels are 0.5 and 1.5, so 0.68 is level 1. The
  `confidence` is Jev's confidence score.

## Say what counts as yes

Whether a message counts as a refund request depends on your bank's rules. Suppose that
at your bank, canceling a purchase counts as one. The question doesn't say so yet:

```python theme={null}
message = "I need to cancel a purchase I made."

answer = read_message(message=message).is_refund
print(f"is_refund: {answer.value} (probability {answer.probability})")
```

```
is_refund: False (probability 0.34)
```

Jev gives 0.34, under the threshold, so `is_refund` comes back `False`.

To change what the question means, give it criteria. For a Noul question, the criteria
say what counts as yes (`true`) and what counts as no (`false`). Here each side has a
rule under `what` and example messages under `examples`: the
[structured form](https://docs.typesafe.ai/primitives/advanced.md#structured-noul-criteria) of Noul criteria. Set
them with the predictor's `set_criteria()` method. DSPy passes them to Jev unchanged:

```python theme={null}
read_message.set_criteria(
    "is_refund",
    {
        "true": {
            "what": "The customer wants money back, including by canceling or reversing a purchase.",
            "examples": ["Can i cancel this purchase?", "How do I reverse a transaction on my account?"],
        },
        "false": {
            "what": "The customer asks about something else, such as a refund they are still waiting for.",
            "examples": ["Why isn't my refund showing in my statement?", "I need to cancel a transfer I made."],
        },
    },
)

answer = read_message(message=message).is_refund
print(f"is_refund: {answer.value} (probability {answer.probability})")
```

```
is_refund: True (probability 0.89)
```

With the criteria, the same message gets 0.89, and `is_refund` comes back `True`.

Criteria that fix one answer can make another wrong, so test a change on labeled messages
before you keep it. The [Question tuning](https://docs.typesafe.ai/cookbooks/question_tuning.md) cookbook does that
in a loop, on hundreds of labeled messages.

## Open it in the playground

Every request DSPy sends goes through `CachedJev`, which keeps its state and questions in
`engine.sent` in the form Jev receives them. The last entry is the request for the
message above, criteria included. To open it in the TypeSafe playground, where you can
edit the questions and run them again, pass it to `make_playground_link()` from
`cooksafe`.

```python theme={null}
from cooksafe import make_playground_link
from IPython.display import Markdown, display

request = engine.sent[-1]
print(json.dumps(request, indent=2))
link = make_playground_link(request["state"], request["questions"])
display(Markdown(f"🔗 [Open in the TypeSafe playground]({link})"))
```

```text expandable theme={null}
{
  "state": {
    "instructions": "A message that a customer sent to a bank's support chat.",
    "input_fields": "1. `message` (str): The customer's message.",
    "inputs": {
      "message": "I need to cancel a purchase I made."
    }
  },
  "questions": {
    "is_refund": {
      "instructions": "Does the customer ask for a refund?",
      "type": "noul",
      "criteria": {
        "true": {
          "what": "The customer wants money back, including by canceling or reversing a purchase.",
          "examples": [
            "Can i cancel this purchase?",
            "How do I reverse a transaction on my account?"
          ]
        },
        "false": {
          "what": "The customer asks about something else, such as a refund they are still waiting for.",
          "examples": [
            "Why isn't my refund showing in my statement?",
            "I need to cancel a transfer I made."
          ]
        }
      }
    },
    "topic": {
      "instructions": "What is the message about?",
      "type": "choice",
      "criteria": {
        "card_payment": "A card payment: declined, reverted, charged twice, or not recognized.",
        "transfer": "A bank transfer: sending one, canceling one, or one that hasn't arrived.",
        "refund": "A refund: asking for one, or one that hasn't arrived."
      }
    },
    "upset": {
      "instructions": "How upset is the customer?",
      "type": "score",
      "criteria": [
        "Calm: a neutral question.",
        "Annoyed: unhappy but polite.",
        "Angry: upset or demanding."
      ]
    }
  }
}
```

[Open in the TypeSafe playground →](https://console.typesafe.ai/playground#share/N4IgJg9gxgrgtgUwHYBcAqCAeKQC4AEIwAOiAJZIDOKATjFCmRFaQaQIL6KWUCGA5gnwoAFrxT5e+WNQiIa+SsgkoIk-ACNeSANYBySopgAHYxBoSoYlADpSAGnykKxmCgD6AMzIIANmEpWJxAARht8AANuPkEI-AAKahoASgI0ESEZVXkDLgQeAQQ7EEdnJFcUQLx8EhBowqDSAEl8JAQEMGE1KG0oP3VXGiteJXwWuF4wItIAXxmSwmMaOWNKjGxqomdKdxoETxgkMCDaiiT6RmYqthAAEQh84QzpGFl5SUodfE9zdT2Do4AfgcwRQAE9jAhGiAkBAYL4QaQoDQyCgECjeCdSLQYFDqrUAO7WaHpTKvbLo-AE7SVLjMBBgzS8KA6RwUKC+GBgCj8TSMnpIPq+Hn4X57ABu6MoIqkg2GSmKpRAWF4cGMvnyQQA2qQAMLafBkaS9fqiMiGOViJTAhakAASEAJ+EgY3wEqlQiktG0fAYTCQooDcEZzKgcNQNoAujMlZ5eL4lFiQETxCTnlk5JSRjpDLwNHCJJRM2akLy-EpHJR6CIPn99odOqIGZI9opGL5fFTeKiRT8aIrgiq1RrrvgdSAAOoiRnmpB6CTBt31o6KESOkUULiM6jiBCICOIkAtNodLrGwX9L00H2eSnjSbTEDRuZK1TGMhQJNnHF+q7QqfiIahhNnkBSCJI+ZuDar4QniNxWBAH54kqyKouiZCYviSK8DQYDuMYvBgvuKDQpwPS4fgBFEcoBBTByFAdI47oWIx0hiDQgiNgSSGOL8sISHsYb8EgZAAF4dAO2LXlQt40KRTK6MI0mULJBBKEcIr0o4ApCppbS8Qo9JPIBVpzhIOEopKYCSSA-wNvJdlHAQ2a9r8WmioZbTGRIpnzi2lkSbMMbBCYSgkVh5BUD+lwsNU9qOvgoUIBI5pPGSbzotBoKwdClBhnsh6oWiGLanq8ZwM5rQIG416dgAjri1D+jZ7BILCYIdAQhxiKYjIaG4lEQMKaItaWNBgl1xhhR5zp7to3KlsUz4LCAvDvgAalK-qbOKIQgDMQA)

## Next steps

* [Question tuning](https://docs.typesafe.ai/cookbooks/question_tuning.md): tune a question's wording and criteria
  against hundreds of labeled messages, with a loop written as a DSPy optimizer.
* The [DSPy Jev tutorial](https://dspy.ai/current/tutorials/jev_decisions/) covers
  thresholds, the `ReAnchor` optimizer, and saving and loading a predictor.
* The
  [DSPy decision types reference](https://dspy.ai/current/api/experimental/DecisionTypes/)
  documents `Noul`, `Choice`, `Score`, Jev as a `dspy.LM`, and the predictor's
  `fields`, `set_criteria()`, `save()`, and `load()`.
* [Primitives](https://docs.typesafe.ai/primitives) and [confidence](https://docs.typesafe.ai/confidence.md) explain Noul, Choice, and
  Score, and how confidence is calculated.


This documentation is built and hosted on [Mintlify](https://mintlify.com), a developer documentation platform.