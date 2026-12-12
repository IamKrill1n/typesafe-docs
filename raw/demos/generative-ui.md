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

# Generative UI with Jev

> Type a message into an HR portal, and the forms and information the message calls for appear as you type. Each time you stop typing, the app sends one Jev request. For each UI component, Jev gives the probability that the message needs it. For each form field, Jev picks a value from options that the app supplies. The app decides which components appear.

[Generative UI demo video](https://player.vimeo.com/video/1252641748)

## The problem

An HR portal puts each task on its own screen: leave requests on one, expense claims on another, the payslip on a third. Someone who wants Friday off and a taxi fare paid back has to find two forms and fill them in by hand. A screen built from what they type would mean they don't have to look for the forms.

## Why Jev fits

A person reading the message can tell in a moment which forms and information it calls for, and which value goes in each form field. Jev makes each of those judgments and returns it as a probability, fast enough for the app to ask again every time the user stops typing. The app turns the probabilities into a screen, using rules you can read and test.

## Jev picks from the UI components you built

The Acme People HR portal has 8 components: leave balance, a time-off form, the team calendar, the payslip, an expense claim form, a company policy, a message to the user's manager, and benefits. Each one is built in advance with its own fields.

Jev judges how likely the user is to want each component based on what they've typed so far, and the app decides which ones to show. For each form field, Jev picks one option from a list that the app supplies. Some lists are fixed, such as the leave types. The app builds the others for each message, such as the amounts written in it or the working days around today. So every screen is made of components you built, and every value in it is one your code put on the list. In the [pre-parsed value extraction cookbook](https://docs.typesafe.ai/cookbooks/pre_parsed_value_extraction_cookbook.md), code finds the possible values and Jev picks one in the same way.

![Acme People after the message 'Take Friday off for my sister's wedding and claim the £40 taxi from Tuesday': a time-off form filled with personal leave on Friday 4 December, an expense claim form filled with 40, travel and Tuesday 1 December, two suggestion chips, 'Your manager?' and 'Team calendar?', and the 'Why this UI' inspector on the right.](https://mintcdn.com/ts-docs/mAK8bvs4nvAzsxGq/images/demos/generative-ui/screen.webp?fit=max\&auto=format\&n=mAK8bvs4nvAzsxGq\&q=85\&s=3c76607ec2aec9fd0889aad02ddcede5)

## Asking Jev 23 questions as the user types

When the user stops typing for 250 ms, the app sends one request. The state is the message and today's date, and the request asks 23 questions, or 24 when the app finds an amount in the message:

| Questions | Type | What they ask |
| - | - | - |
| 8 | Noul | One per component, such as "Does the user want to book time off?" |
| 1 | Noul | Out of scope: is the message about something an HR portal doesn't handle? |
| 8 or 9 | Choice | One per form field: leave type, start date, end date, the weekday the user names, the week they put it in, the expense's category, date and amount, and the policy the user asks about. |
| 6 | Noul | Whether the message gives a value at all. Five ask about the reason for the time off, the days, the amount spent, what it was spent on, and the day it was spent. The sixth asks whether one of the policies fits. |

The form field questions go in the same request as the component questions, before the app knows whether each field's component will be shown. The app uses a field's answer only when its component is on screen. This is the [speculative fan-out](https://docs.typesafe.ai/patterns/fan-out.md) pattern, which asks questions before you know whether you'll need the answers. Jev answers all the questions in a request in parallel. When the user starts typing again, the app cancels any request that hasn't come back yet.

```mermaid actions={true} theme={null}
%%{init: {"fontFamily": "Inter, sans-serif", "flowchart": {"rankSpacing": 35, "wrappingWidth": 300, "subGraphTitleMargin": {"top": 12, "bottom": 36}}}}%%
flowchart LR
    msg["typed message<br/>+ today's date"]

    subgraph req["Jev answers every question<br/>in parallel"]
        direction TB
        pan["<b>Noul</b> per component:<br/>does the user want it?"]
        oos["<b>Noul:</b> out of scope?"]
        fld["<b>Choice</b> per form field:<br/>which option?"]
        said["<b>Noul</b> per form value:<br/>does the message give it?"]
        %% invisible links stack the questions; they are answered in parallel
        pan ~~~ oos ~~~ fld ~~~ said
    end

    msg -- "one request<br/>when typing stops" --> req
    req -- "one response:<br/>a probability<br/>per answer" --> code{"<b>truth table</b><br/>in your code"}
    code green_show@-- "clear yes" --> show["show the component<br/>and fill its fields"]
    code blue_chip@-- "unsure" --> chip["suggestion chip<br/>for the user to click"]
    code purple_hide@-- "clear no" --> hide["hide the component"]
    code orange_llm@-- "no component shown,<br/>out of scope" --> llm["LLM reply<br/>when the user<br/>presses Enter"]
    code -- "no component shown,<br/>not out of scope" --> wait["ask the user<br/>to keep typing"]
    %% Branch colours (styles.css): node classes and green_/blue_/purple_/orange_ edge ids.
    class show neonGreen
    class chip neonBlue
    class hide neonPurple
    class llm neonOrange
    %% Branch edges flow (styles.css pauses this under prefers-reduced-motion).
    green_show@{ animate: true }
    blue_chip@{ animate: true }
    purple_hide@{ animate: true }
    orange_llm@{ animate: true }
```

The app could take voice instead of typing. It would send each partial transcript from a streaming speech-to-text service as the message.

## Judgments from Jev, decisions in code

The app applies a truth table to Jev's answers. The table is a list of rules that says what the screen shows for each answer:

| Jev's answers | What the screen shows |
| - | - |
| A component's Noul is above 0.7 | The component. Components are ordered by probability, and those already on screen keep their place. |
| A component's Noul is between 0.3 and 0.7 | A suggestion chip, such as "Your manager?", that opens the component when clicked. |
| A component's Noul is below 0.3 | Nothing. |
| No component is shown, and the out-of-scope Noul is above 0.7 | An offer to answer with an LLM. |
| No component is shown, and the out-of-scope Noul is 0.7 or below | "Keep typing", plus a suggestion chip for each component between 0.3 and 0.7. |

Jev always picks an option for a Choice question, even when the message gives no value for that field. So the request also asks 6 Noul questions about whether the message gives a value, such as "Does `message` say how much the user spent?". The app fills a field only when the Noul for its value is above 0.7. For "I need to take Friday off", the app fills the dates and keeps the leave type empty for the user to choose.

Leave can't start or end on a weekend or a bank holiday, so the app moves the start forward and the end back. The app also works out the number of working days, the leave balance after the request, and which teammates are off on the same days. The questions and all the thresholds are in one file, so changing the probability at which a component appears is a one-line edit.

## "Next Friday": Jev reads the words, the app finds the date

[Jev reads dates as text, not as ordered quantities](https://docs.typesafe.ai/model-jaggedness.md#date-and-time-comparison). So for a named weekday, Jev answers two Choice questions. One asks which day of the week the user names. The other asks which week they put it in, with "this" for "Friday" or "this Friday" and "next" for "next Friday" or "Friday next week". The app turns that pair into a date using the portal's rule, which is that "next Friday" is the Friday of the following week. When the message gives a calendar date, such as "Monday 4th Jan", the app uses it instead of the weekday. The [date extraction cookbook](https://docs.typesafe.ai/cookbooks/date_extraction_cookbook.md) splits the work the same way.

For other phrases, such as "the 21st to the 24th" or "between Christmas and New Year", the app lists the possible dates. It labels each one with facts it has worked out:

* how many days away it is
* which week it falls in
* whether it's a bank holiday
* whether the portal's rule reads the user's phrase as that date

For example:

```text wrap theme={null}
Friday, 18 December 2026 (in 9 days, next week); the portal reads “next Friday” as this date
```

Jev picks the date the user means from those labels. When the second most likely start date has a probability above 0.2, the form asks "Did you mean …?", and one click switches to it.

## Messages that fit no component go to an LLM

"Write a thank-you note to my team for finishing the launch" fits no component, and the out-of-scope Noul is above 0.7. The screen offers an answer from an LLM. The LLM runs only when the user presses Enter, so half-typed text never reaches it.

## Build it

> [card] [Get an API key](https://console.typesafe.ai/keys)
>
> Create a key in the TypeSafe console.

> [card] [JavaScript SDK](https://docs.typesafe.ai/sdk/javascript.md)
>
> Install `@typesafe-ai/sdk` and send your first request.

This script sends a cut-down version of the request that the demo sends each time the user stops typing. It asks 5 of the 8 component questions, the out-of-scope question, the expense amount Choice question, and the Noul question that asks whether the message gives an amount. It prints each component's probability and what the truth table does with it.

> [accordion] One request in TypeScript
>
> ```typescript ui.ts theme={null}
> // Pick the components for one typed message, and fill one field from the amounts found in the message.
> //
> // npm install @typesafe-ai/sdk@0.7.0 && npm pkg set type=module
> // TYPESAFE_API_KEY=... node ui.ts "Take Friday off and claim the £40 taxi from Tuesday"
> import { TypeSafeClient, choice, noul, type Questions } from "@typesafe-ai/sdk";
>
> const client = new TypeSafeClient({ defaultModel: "jev-1.14.0" });
> const SHOW = 0.7; // a component whose Noul is above this is shown
> const HIDE = 0.3; // below this it's hidden. In between it becomes a suggestion chip
> const OUT_OF_SCOPE = 0.7; // with no component shown and out_of_scope above this, offer an answer from an LLM
> const SAID = 0.7; // a field is filled only when the Noul for "does the message give this value?" is above this
>
> // One Noul per UI component: "Does the user want…?"
> const COMPONENTS = {
>   leave_request_form: noul("Does the user want to book time off?", {
>     true: "The user says they want or need to take one or more days off, including sick days.",
>     false: "The message doesn't say the user wants to take time off; for example, it only asks about leave rules or balances.",
>   }),
>   team_calendar: noul("Would the user want to see when their teammates are off?", {
>     true: "The user asks who is away, or is planning time off on specific days and would want to avoid clashing with teammates.",
>     false: "The message isn't about anyone being away from work on particular days.",
>   }),
>   expense_claim_form: noul("Does the user want to claim back money they spent for work?", {
>     true: "The user mentions a cost they paid for work, such as a taxi, train, client meal or equipment. Paying for something for work is reason enough to claim it.",
>     false: "The message doesn't mention money the user spent that they want back.",
>   }),
>   payslip_summary: noul("Does the user want to see their pay or payslip?", {
>     true: "The user asks about their salary, pay, tax, deductions or payslip.",
>     false: "The message doesn't ask about the user's own pay.",
>   }),
>   manager_contact: noul("Does the user want to contact their manager?", {
>     true: "The user wants to talk to, message or ask their manager about something.",
>     false: "The message doesn't involve contacting the user's manager.",
>   }),
>   // ...
> };
>
> const message = process.argv[2] ?? "Take Friday off for my sister's wedding and claim the £40 taxi from Tuesday";
> const state = { message }; // the demo also sends today's date, for the date questions
>
> // Find the amounts written in the message. Jev picks one of them and never writes a number itself.
> const amounts = [...message.matchAll(/£(\d+(?:\.\d{1,2})?)/g)].map((m) => m[1]);
>
> const questions: Questions = {
>   ...COMPONENTS,
>   out_of_scope: noul("Is `message` about something an HR self-service portal doesn't handle?", {
>     true: "The message is about something unrelated to the user's leave, pay, expenses, benefits, manager or company policies, such as the weather, general knowledge, coding help or chit-chat.",
>     false: "The message is about the user's leave, pay, expenses, benefits, manager or company policies, or it is too short to tell.",
>   }),
>   // The expense amount questions are asked before we know whether the expense component will
>   // show. Jev always picks an option for a Choice, so this Noul asks whether the message gives
>   // an amount at all.
>   expense_amount_said: noul("Does `message` say how much the user spent?", {
>     true: "The message gives the cost of the thing the user wants to claim back.",
>     false: "The message doesn't give the cost of anything the user wants to claim back.",
>   }),
>   // ...
> };
> if (amounts.length > 0) {
>   questions.expense_amount = choice(
>     "How much did the user spend on the thing they want to claim back?",
>     Object.fromEntries(amounts.map((a) => [`amount_${a.replace(".", "_")}`, `£${a}`])),
>   );
> }
>
> const { answers } = await client.systemOne({ state, questions });
> const p = (id: string) => (answers[id] as { noul: number }).noul;
>
> // The truth table: show, suggest or hide each component.
> const components = Object.keys(COMPONENTS).filter((id) => p(id) > SHOW);
> for (const id of Object.keys(COMPONENTS)) {
>   const ui = p(id) > SHOW ? "show" : p(id) >= HIDE ? "chip" : "hide";
>   console.log(`${id.padEnd(20)} ${p(id).toFixed(2)}  ${ui}`);
> }
> if (components.length === 0) {
>   const outOfScope = p("out_of_scope") > OUT_OF_SCOPE;
>   console.log(outOfScope ? "no component shown: offer an answer from an LLM" : "no component shown: ask the user to keep typing");
> }
>
> // Use a field only when its component is shown and the message gives its value.
> if (components.includes("expense_claim_form") && p("expense_amount_said") > SAID && "expense_amount" in answers) {
>   const picked = (answers.expense_amount as { choice: string }).choice;
>   console.log(`expense amount: £${amounts.find((a) => `amount_${a.replace(".", "_")}` === picked)}`);
> }
> ```

If you'd rather start from a library for generating UI with Jev, [json-render](https://json-render.dev/docs/jev) by Vercel Labs has an experimental Jev integration, `experimental_composeSpec`, that builds a screen from a catalog of components you define.


This documentation is built and hosted on [Mintlify](https://mintlify.com), a developer documentation platform.