---
name: copy-ab-test-plan
description: "Plans a fair A/B test (split test) of copy such as a headline, button, offer line or email subject: a written hypothesis, one meaningful change, the metric that decides it, the sample size and run time needed before reading results, and a log so the lesson is kept. Use when someone asks \"should we A/B test this headline\", \"which copy is better\", \"split test our landing page\", \"how long should an A/B test run\", \"how many visitors do I need\", or wants to compare two versions of copy."
license: MIT
---

# A/B Test Plan for Headlines and Copy

A copy test is only useful if it can tell a real difference from noise and teaches something you can use on the next page. Most copy tests fail on both counts: they test tiny wording changes on small traffic, stop the moment one version looks ahead, and record nothing. This skill plans the test before it starts, so the result means something. The agent plans and reads results; the user sets the test live in their own tool.

## Is a test the right move?

Ask first:

- **How much traffic and how many conversions does this page get?** If the page converts a handful of people a week, a test may take months to reach a clear answer. Say so, and suggest learning another way: customer interviews, a five-second test, or a bolder change judged on judgement and research.
- **Is the current copy broken?** If the headline is plainly unclear, fix it. Testing a known problem wastes traffic.
- **Can the tool run it properly?** Random assignment, one version per visitor, and conversion tracking that works. Ask the user to confirm tracking fires on both versions before launch.

## Write the hypothesis

```text
Because <evidence: research, data, a customer quote>,
we believe changing <element> from <A> to <B>
for <audience / traffic source>
will increase <primary metric>,
because <reason about the reader>.
```

Example: "Because seven of the last twenty sales calls began with 'Do I need an accountant to set this up?', we believe changing the headline from 'Smart bookkeeping for small business' to 'Bookkeeping you can set up without an accountant' for search visitors will increase trial starts, because it answers the doubt that stops them."

A hypothesis with a reason teaches something whatever the result. "Let's see which one wins" teaches only which one won, this time.

## Choose what to change

- **Test ideas, not synonyms.** A new angle, offer, objection answer or proof point. Changing "Get started" to "Start now" rarely moves enough to measure on ordinary traffic.
- **One idea per test.** If version B changes the headline, image and button, a win cannot be explained. Change several elements only when they express one idea, and say so in the hypothesis.
- **Test where the traffic is.** A headline or main button on a busy page learns faster than a footer line.

## Pick the metric before starting

- **Primary metric:** the action the copy is meant to cause, such as trial starts or purchases. Not clicks on a button if what matters is completed signups.
- **Guardrail metrics:** things that must not get worse, such as refund rate, unsubscribes, lead quality or revenue per visitor. A headline that doubles signups with people who never use the product is not a win.
- Write both down before launch. Choosing the metric after seeing results is how people fool themselves.

## Sample size and duration

- Use a sample size calculator with the page's current conversion rate and the smallest lift worth acting on. It tells you how many visitors each version needs. Write that number down.
- Sanity-check the calculator with a rough rule for two-sided 5% significance and 80% power: visitors per version is about 16 x p x (1 - p) / d squared, where p is the current conversion rate and d is the absolute lift you want to detect. Hypothetical page: p = 3% (0.03), smallest lift worth acting on = 20% relative, so d = 0.006. Then 16 x 0.03 x 0.97 / 0.000036 = 0.4656 / 0.000036, about 12,900 visitors per version, about 25,900 in total. At 2,000 visitors a week to the page, split between both versions, that is about 13 weeks. This rule is an approximation; use the calculator's number in the plan.
- Run for whole weeks, so weekday and weekend visitors are both counted, and for at least the time it takes to reach the planned sample.
- **Do not stop early because one version is ahead.** Checking repeatedly and stopping at the first good-looking moment produces false winners. If the tool uses a method that allows early stopping, follow that method's own rules.
- Avoid big outside changes during the test: a price change, a new ad campaign, a sale. If one happens, note it in the log.

## Reading the result

- Report the measured difference with its range (confidence interval or the tool's equivalent), not only "B won".
- A result inside the noise is "no detectable difference", not "A and B are the same". Both copies may be fine; pick on other grounds.
- Check guardrails and segments the user named in advance. Hunting through many segments after the fact will find a "winner" by chance.
- One win is one data point. If it matters, repeat or confirm the idea on another page.

## The test log

Keep one row per test so lessons build up:

```text
| Date range | Page | Hypothesis (short) | A | B | Visitors per arm | Primary result (with range) | Guardrails | Decision | Lesson |
```

## Hand-off

Give the user the written plan: hypothesis, versions, primary and guardrail metrics, planned sample and duration, and the stop rule. Ask them to confirm before they launch it. Never change live pages or test settings yourself.
