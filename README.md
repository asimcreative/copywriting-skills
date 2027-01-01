# Copywriting Skills: 17 agent skills for copywriting: landing pages, headlines, calls to action, product descriptions and clear, honest marketing copy

**Copywriting Skills is a free, open-source collection of 17 agent skills for copywriting: copy briefs, customer research, value propositions, headlines, landing page copy, product descriptions, calls to action, pricing pages, UX microcopy, meta descriptions, A/B tests and clarity edits. Each skill is a SKILL.md file that teaches an AI agent the questions to ask, the order of work, the traps and the checks for one copywriting job, and it never invents testimonials, numbers or guarantees. They use the open Agent Skills format, so they work in Claude Code, Codex, Cursor and other agents.**

[![CI](https://github.com/asimcreative/copywriting-skills/actions/workflows/ci.yml/badge.svg)](https://github.com/asimcreative/copywriting-skills/actions/workflows/ci.yml) [![Skills: 17](https://img.shields.io/badge/skills-17-0c6b4e.svg)](#all-17-skills) [![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE) [![PRs welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](CONTRIBUTING.md)

**[Browse and search the skills on the website](https://asimcreative.github.io/copywriting-skills/)**

If these skills save you time, a ⭐ star on GitHub helps other people find them.

## Install

Choose skills from a list, for any supported agent (needs Node.js 22 or newer):

```bash
npx skills add asimcreative/copywriting-skills
```

Install one skill by name:

```bash
npx skills add asimcreative/copywriting-skills --skill landing-page-copy
```

In Claude Code, add the marketplace once, then install the plugin:

```text
/plugin marketplace add asimcreative/copywriting-skills
/plugin install copywriting-skills@copywriting-skills
```

To install by hand, copy a folder from `skills/` into your agent's skills folder, for example `.claude/skills/`.

## All 17 skills

| Skill | What it does |
| --- | --- |
| [call-to-action-copy](skills/call-to-action-copy/SKILL.md) | Writes call to action (CTA) copy: button text and the line beside it, so the reader knows what happens when they click, matched to how ready they are, with honest fear-reducing microcopy, a lighter secondary action and the same wording across the whole flow. |
| [case-study-writer](skills/case-study-writer/SKILL.md) | Writes a short, credible customer case study or success story: picks the right customer, plans the interview questions, gets permission, tells the story as situation, problem, decision, change and result, uses only figures the customer confirms, and cuts pull quotes and a one-line result for other pages. |
| [claims-and-proof-check](skills/claims-and-proof-check/SKILL.md) | Checks marketing copy line by line for claims that need evidence: numbers, "best" and other superlatives, comparisons, testimonials, health, green and price claims. |
| [copy-ab-test-plan](skills/copy-ab-test-plan/SKILL.md) | Plans a fair A/B test (split test) of copy such as a headline, button, offer line or email subject: a written hypothesis, one meaningful change, the metric that decides it, the sample size and run time needed before reading results, and a log so the lesson is kept. |
| [copy-brief-intake](skills/copy-brief-intake/SKILL.md) | Turns a vague request like "write some copy for our new page" into a one-page copywriting brief that names the reader, their awareness stage, the single action, the offer, the proof on hand, the voice and what must not be said, before any words are drafted. |
| [copy-clarity-edit](skills/copy-clarity-edit/SKILL.md) | Edits marketing, website or product copy for clarity in ordered passes (purpose, structure, sentences, words, rhythm), cutting jargon, filler, passive voice and vague claims while keeping the meaning and brand voice, and explains each change. |
| [features-to-benefits](skills/features-to-benefits/SKILL.md) | Turns a list of product features into reader benefits with a feature, advantage, benefit ladder, keeps the proof attached to each benefit, and decides which benefits lead the page and which stay as supporting detail or specs. |
| [headline-writer](skills/headline-writer/SKILL.md) | Writes and ranks headlines for landing pages, websites, articles, ads and emails: drafts many options across angles (outcome, pain, who it is for, objection, how to), scores and cuts the weak ones, and pairs the best with a subheadline. |
| [landing-page-copy](skills/landing-page-copy/SKILL.md) | Writes the full copy for a landing page or sales page section by section, from hero headline to final call to action, choosing page length and section order from the reader's awareness and the size of the ask, with proof and objections placed where doubts arise. |
| [landing-page-copy-audit](skills/landing-page-copy-audit/SKILL.md) | Audits the copy on an existing landing page, homepage or sales page against a scored checklist: first-screen clarity, message match with the ad or email, benefits, proof, objections, calls to action, form friction and readability, then ranks fixes by impact and effort with rewrites for the top three. |
| [meta-title-description-writer](skills/meta-title-description-writer/SKILL.md) | Writes SEO page titles (title tags) and meta descriptions that match what searchers look for, still make sense when cut short in results, stay unique across a site, and describe the page honestly so the click is not wasted, including patterns for whole catalogues. |
| [microcopy-writer](skills/microcopy-writer/SKILL.md) | Writes UX microcopy, the small words inside a product or site that guide people through a task: form labels and hints, error messages, empty states, confirmation dialogs, loading and success messages, and tooltips, kept short, clear, kind and consistent. |
| [objection-handling-faq](skills/objection-handling-faq/SKILL.md) | Finds the doubts that stop people from buying or signing up (price, risk, effort, fit, trust, timing), ranks them, and writes honest answers as an FAQ section, inline reassurance lines or an objections block, placed where each doubt arises on the page. |
| [pricing-page-copy](skills/pricing-page-copy/SKILL.md) | Writes pricing page copy that helps visitors pick the right plan fast: plan names and one-line descriptions, a comparison table that shows differences, honest billing, tax, trial and cancellation terms, a recommended plan, button text and answers to price objections. |
| [product-description-writer](skills/product-description-writer/SKILL.md) | Writes ecommerce product descriptions that help a shopper picture owning the item and decide fast: a scannable structure, sensory and use-case detail, exact specs from the seller's facts, answers to the reasons items get returned, and one template for a whole catalogue. |
| [value-proposition-builder](skills/value-proposition-builder/SKILL.md) | Builds a clear value proposition from what the product does, who it is for and what they use today, then turns it into a one-line statement, a short supporting paragraph and three proof points that every page and ad can reuse, with tests to check it. |
| [voice-of-customer-research](skills/voice-of-customer-research/SKILL.md) | Mines reviews, support tickets, sales call notes, surveys and forum threads for the exact words customers use about their problem, their doubts and the result they want, then sorts them into a message bank a copywriter can write from, with sources and rough counts. |

## Good skills to try first

| Your problem | Skill |
| --- | --- |
| I need a landing page for my product and don't know where to start. | [landing-page-copy](skills/landing-page-copy/SKILL.md) |
| My headline is boring and nobody scrolls past it. | [headline-writer](skills/headline-writer/SKILL.md) |
| People visit my page but don't sign up. What's wrong with it? | [landing-page-copy-audit](skills/landing-page-copy-audit/SKILL.md) |
| Our features list reads like a spec sheet. Why would anyone care? | [features-to-benefits](skills/features-to-benefits/SKILL.md) |
| I have a spreadsheet of products and need descriptions for all of them. | [product-description-writer](skills/product-description-writer/SKILL.md) |
| Can we really say we are the best and fastest? | [claims-and-proof-check](skills/claims-and-proof-check/SKILL.md) |

## Who it is for

For freelance copywriters, marketers, founders and small business owners who write their own pages, and for anyone who wants an agent to ask the right questions before it writes. You get skills that start from a real brief and real customer words, write pages section by section, turn features into benefits, answer objections honestly, check every claim for proof, and edit for clarity without flattening the brand voice. The skills never invent testimonials, numbers or guarantees, and they hand drafts back to you instead of publishing them.

## How a skill works

1. The agent sees only the name and description of each installed skill.
2. When your request matches a description, the agent loads the full instructions.
3. The agent follows the steps, checks the result, and tells you what it did and what it could not check.

You can also name a skill yourself: "Use the landing-page-copy skill."

## What is in each skill

- **A clear trigger:** the situations and the words people use when they need it.
- **The order of work:** what to find out first and what to do next.
- **Known traps:** the mistakes that cause real problems.
- **Proof:** how to check that the result is right.
- **Limits:** what needs your decision or approval, and what the agent must not guess.

## Quality checks

`npm test` runs on every change. It checks the format of every skill, every relative link, the syntax of code samples, filler wording and promises that cannot be kept, and how much text any two skills share. It cannot prove that advice fits your situation, so review what your agent does.

## FAQ

### What is the difference between a feature and a benefit in copywriting?

A feature is what the product is or does, such as nightly bank sync. A benefit is what that changes for the reader, such as numbers that are right when a client asks for a quote. Strong copy usually leads with the benefit and gives the feature as the reason to believe it.

### How long should a landing page be?

As long as the reader needs to make the decision. A free signup from a warm ad can work with a short page, while an expensive or unfamiliar purchase needs more sections for proof, objections and the offer. List what the reader must believe before acting, and give each belief a section.

### What makes a good call to action?

A good call to action starts with a verb, says what the reader gets, and matches what actually happens after the click. A short line near the button that removes one fear, such as whether a card is needed, helps if it is true.

### Can AI write good marketing copy?

An AI agent can draft fast and give many options, but the copy is only as good as the brief, the customer research and the facts it is given. These skills make the agent ask for the reader, the offer and the proof first, refuse to invent claims, and hand the draft back for a person to check and publish.

### Can I use customer reviews as testimonials on my website?

Use only real reviews, do not change their meaning, and get the customer's permission before featuring their name or words in marketing. Rules on endorsements and disclosure of paid or gifted reviews differ by country, so check your advertising regulator's guidance.

### How long should a meta description be?

There is no fixed character limit, because search engines cut snippets by display width and may rewrite them. Put the most important words first, make the opening make sense on its own, and check the length in a current preview tool.

### What are agent skills?

An agent skill is a folder with a SKILL.md file: a short description that says when it applies, and instructions for doing one kind of task well. The agent reads the full instructions only when your request matches the description.

### Which tools can use these skills?

Any agent that supports the open Agent Skills format, including Claude Code, Codex, Cursor and GitHub Copilot. The files are plain Markdown, so you can also paste one into any chat assistant.

### Are these skills free for commercial work?

Yes. The MIT license covers personal, client and commercial use.

### Can I suggest or fix a skill?

Yes. Open an issue or a pull request at https://github.com/asimcreative/copywriting-skills. Corrections with a source are the most welcome.

## See also

- [web-dev-skills](https://github.com/asimcreative/web-dev-skills): 410 agent skills for web developers
- [More open-source projects by the author](https://github.com/asimcreative)

If a skill saved you time, a star helps other people find it.

## License and author

[MIT](LICENSE). Made by [Muhammad Asim Saleem](https://www.asimsaleem.dev), a full-stack developer from Karachi, Pakistan.
