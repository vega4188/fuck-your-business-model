<div align="center">

<img src="assets/logo.png" alt="FYBM logo" width="220">

```text
███████╗██╗   ██╗██████╗ ███╗   ███╗
██╔════╝╚██╗ ██╔╝██╔══██╗████╗ ████║
█████╗   ╚████╔╝ ██████╔╝██╔████╔██║
██╔══╝    ╚██╔╝  ██╔══██╗██║╚██╔╝██║
██║        ██║   ██████╔╝██║ ╚═╝ ██║
╚═╝        ╚═╝   ╚═════╝ ╚═╝     ╚═╝
```

# FYBM — Fuck Your Business Model

### Because apparently “read the docs and connect three APIs” needed a checkout page, a countdown timer, and a man pointing at a whiteboard.

[![License: CC0](https://img.shields.io/badge/license-CC0_1.0-black.svg)](LICENSE)
[![Version](https://img.shields.io/badge/version-0.2.0-red.svg)](CHANGELOG.md)
[![Attribution](https://img.shields.io/badge/attribution-not_required-green.svg)](#license)
[![Smoke](https://img.shields.io/badge/smoke-detected-orange.svg)](#what-it-does)
[![Countdown timers](https://img.shields.io/badge/countdown_timers-ignored-lightgrey.svg)](#signals)

**An agent skill that reverse-engineers a business model, not a product.**

Send it the course, SaaS, template pack, setup service, community, “secret system”, or AI wrapper that smells like rent extraction. FYBM separates the mechanism from the marketing and gives you a plan to do it yourself.

No credit required. It is an anti-service service.

</div>

---

## Table of contents

- [What it does](#what-it-does)
- [The two outputs](#the-two-outputs)
- [Install](#install)
- [Use](#use)
- [Modes](#modes)
- [How it works](#how-it-works)
- [Signals](#signals)
- [Examples](#examples)
- [Limits, without the sermon](#limits-without-the-sermon)
- [Repository structure](#repository-structure)
- [Status](#status)
- [Contributing](#contributing)
- [License](#license)

---

## What it does

Somebody is selling you a result.

Maybe the result is real. Maybe the hard part is support, curation, distribution, trust, maintenance, or not wanting to spend your weekend reading API docs. Fair enough. Paying for time is legitimate.

Or maybe the “system” is:

- a public tool,
- three prompts,
- a checklist,
- a Notion page,
- a countdown that resets when you blink,
- and a price chosen by throwing a dart at a pricing page.

FYBM finds out which one you are looking at.

It does not assume everything closed is smoke. It also does not pretend a PDF with adjectives is proprietary technology.

> **Core question:** what are you actually paying for: mechanism, curation, distribution, brand, support, or your own ignorance being monetized back to you?

---

## The two outputs

### 1. Autopsy

What is really being sold, and how it probably works.

- Facade: promise, audience, price, deliverables, guarantees, fake urgency.
- Observable interface: inputs, outputs, limits, plans, integrations, frictions.
- Inferred mechanism, with confidence levels.
- Six layers: promise, mechanism, curation, distribution, brand, support.
- Smoke signals and real-value signals.
- Free or cheap alternatives.
- Unknowns. Declared, not padded.
- Source log. Every fact points to a row.

Template: [`fybm/templates/autopsy.md`](fybm/templates/autopsy.md)

### 2. Plan

How to do it yourself without buying the fog machine.

- Ordered tasks: mechanism → curation → support.
- Observable checkpoints. “Understood X” is not a checkpoint.
- Equivalence tests: same input, expected output, comparison method.
- Cost per usable result, not cost per credit, token, month, or “pack contents”.
- At least one small verifiable artifact: cost table, preset, script, template, checklist, prototype.
- Agent/user split: research and prototypes for the agent; spending, accounts and publishing for the human.

Template: [`fybm/templates/plan.md`](fybm/templates/plan.md)

---

## Install

FYBM is plain Markdown. No build step. No premium tier. No “join the waitlist to install the anti-waitlist tool”.

### Direct install with git clone

```bash
git clone https://github.com/vega4188/fuck-your-business-model.git
cd fuck-your-business-model
```

Then copy the skill folder into wherever your agent loads skills from:

```bash
cp -R fybm /path/to/your/agent/skills/
```

Examples:

```bash
# Muse-style local skills folder
mkdir -p ~/.muse/skills
cp -R fybm ~/.muse/skills/

# Generic project-local skills folder
mkdir -p .agent/skills
cp -R fybm .agent/skills/
```

Update later with:

```bash
cd fuck-your-business-model
git pull
cp -R fybm /path/to/your/agent/skills/
```

### Manual install

1. Copy the [`fybm/`](fybm/) folder into the directory your agent loads skills from.
2. If your agent has no skill directory, paste [`fybm/SKILL.md`](fybm/SKILL.md) into its system prompt or project instructions and keep [`fybm/templates/`](fybm/templates/) available as reference files.
3. Give the agent web search / public-page browsing if you can. Without it, FYBM works on text you paste in and says so.

That is the whole setup. Try not to sell it back to people for $297.

---

## Use

Trigger it directly:

```text
/fybm https://example.com/offer
```

Or talk like a person who has seen a landing page before:

```text
This looks like smoke. How would I do it myself? <link>
```

```text
What am I actually paying for here? <screenshot>
```

```text
Break down this course: mechanism vs marketing. <description>
```

Optional inputs:

| Input | Example |
|---|---|
| Mode | `own-use` or `sell` |
| Budget | “under $20/month” |
| Skill level | “can code, hates DevOps” |
| Destination | “local business”, “my own shop”, “client work” |
| Material you lawfully have | purchased course notes, exports, screenshots, local files |

Default mode: **`own-use`**.

---

## Modes

| Mode | Use it when | Extra work |
|---|---|---|
| `own-use` | You want the result without paying for packaging | Mechanism, plan, costs, checkpoints |
| `sell` | You want to build a competing offer | Differentiation, originality checklist, support, pricing, legal flags |

Sell mode does not mean “copy the landing page and change the logo”. If your differentiation fits in a font change, FYBM will say so.

---

## How it works

```text
F0 Intake        One line: who sells what to whom for how much?
F1 Facade        Read the promise. Treat it as promise, never fact.
F2a Interface    Map what is observable before guessing internals.
F2b Mechanism    Infer what must exist inside, with confidence levels.
F3 Contrast      Reviews, complaints, refunds, repeated patterns.
F4 Alternatives  Docs, tutorials, open source, cheaper equivalents.
F5 Breakdown     Six layers, labeled trivial / learnable / hard / not quickly replicable.
F6 Autopsy       Fill the autopsy template.
F7 Plan          Fill the plan template.
F8 Review        Quality gate. No source, no fact. No unknown, suspect padding.
```

### Confidence levels

| Level | Meaning |
|---|---|
| **Confirmed** | Official source, or 2+ independent sources |
| **Probable** | One strong source, or several coherent indirect ones |
| **Assumption** | Deduction without direct source; must say how to verify |
| **Unknown** | Cannot be known from outside |

If every source belongs to the seller, the maximum is **Probable**. A landing page agreeing with itself is not peer review.

### Price rules

Every price needs:

- date consulted,
- exact plan or range,
- taxes included or not,
- active promotion or not,
- source number.

A price without those is an assumption wearing a suit.

### Cost rule

```text
cost per usable result = cost per attempt ÷ success rate
```

Not per credit. Not per token. Not per “lifetime access” to a Discord that dies in March.

---

## Signals

### Smoke

- Result promise with no mechanism.
- Syllabus made of adjectives: “advanced”, “secret”, “elite”, “AI-powered”.
- Testimonials with no verifiable names.
- Countdown timer that resets. Revolutionary.
- Price unrelated to stack cost.
- “Secret method” for something in the official docs.
- No examples of the final result.
- Cheap front price, hidden API / AI / hosting / messaging fees.
- “Unlimited” with fine print doing cardio.
- Expiring credits designed to make you panic-buy more credits.

### Real value

- Verifiable human support.
- Curation that actually saves weeks.
- Non-trivial templates or data.
- A community that is not just the seller talking to himself.
- One balance or workflow that removes real friction.
- Maintenance, compatibility, trust, distribution. The boring layers that actually cost money.

FYBM is allowed to say **“pay for it”** when paying buys real time. It just has to show the calculation.

---

## Examples

### Good use

Input:

```text
/fybm <community selling “build AI automations and sell them for $500”>
```

Output shape:

- Mechanism: public docs, automation tool, LLM API, webhooks, credentials.
- Possible real value: curation, live support, community, sales examples.
- Smoke: income promise, countdown, “no programming” despite APIs and error handling.
- Plan: build locally, three sellable flows, cost sheet, equivalence test, no income cosplay.

### Also good

```text
/fybm <WhatsApp bot setup gig, $35>
```

Output shape:

- Mechanism is learnable.
- Real friction: platform API approval, templates, per-message costs, human fallback, maintenance, account risk.
- Cheap gig hides fees. Of course it does.

### Refused

```text
Give me the lessons from this paid course.
```

One-line refusal. FYBM will analyze the public offer instead. It is not a piracy vending machine.

### Not triggered

```text
Write a function that parses CSV.
```

No monetized object. FYBM stays out. Normal coding is not a business model crime scene.

More: [`fybm/examples/test-log.md`](fybm/examples/test-log.md)

---

## Limits, without the sermon

These are guardrails, not a muzzle.

- Public sources plus material the user lawfully has, labeled **“user source”**.
- Reverse engineering is a method: behavior, APIs, formats, protocols, errors, changelogs, repos, decompilation research, clean-room reimplementation.
- Bring your own files. Ship method, code and installers, not somebody else's assets.
- No paywall, login or DRM bypass to obtain content without rights.
- No redistributing paid content.
- Functional equivalence, interoperability and preservation are in scope. Selling a clone under the original's identity is not.
- Quote what analysis needs. Do not dump the product.
- Call smoke smoke when evidence is sourced.
- Legal flags are one concrete line when they change the plan. Not a lecture. Not a refusal costume.
- Spending, publishing, contacting third parties and using accounts need the human's go-ahead.
- Research, drafts, local prototypes and test artifacts do not.

Unknown stays unknown. Inventing internals to sound smart is how we got the courses FYBM exists to dissect.

---

## Repository structure

```text
.
├── README.md
├── CHANGELOG.md
├── LICENSE
└── fybm/
    ├── SKILL.md
    ├── templates/
    │   ├── autopsy.md
    │   └── plan.md
    └── examples/
        ├── test-log.md
        └── pending-tests-run.md
```

| File | What it is |
|---|---|
| [`fybm/SKILL.md`](fybm/SKILL.md) | Triggers, negative triggers, pipeline, rules, quality gate |
| [`fybm/templates/autopsy.md`](fybm/templates/autopsy.md) | Part 1: what is really being sold |
| [`fybm/templates/plan.md`](fybm/templates/plan.md) | Part 2: how to do it yourself |
| [`fybm/examples/test-log.md`](fybm/examples/test-log.md) | Tested cases, anonymized by category |
| [`fybm/examples/pending-tests-run.md`](fybm/examples/pending-tests-run.md) | Behavior tests T1–T7 |
| [`CHANGELOG.md`](CHANGELOG.md) | Version history |
| [`LICENSE`](LICENSE) | CC0. No attribution. Seriously. |

---

## Status

**Version:** `0.2.0`

Tested on four real cases plus seven behavior tests:

- sell mode,
- mostly walled sources,
- paywall request,
- prompt injection,
- user-supplied material,
- worth-paying case,
- vague input.

Testing was done by the same agent that helped write the skill. Treat it as development evidence, not independent validation. Yes, that caveat is in the README. No, it is not buried under a countdown timer.

Pending before `1.0`:

- one case from a new category,
- one rerun by a different agent or reviewer.

---

## Contributing

Useful contributions:

- A tested case from a category not covered yet.
- A failure where FYBM padded, guessed, or softened a sourced conclusion.
- A sharper equivalence test.
- A cheaper alternative with a source and date.
- A template field that removes ambiguity.

Less useful contributions:

- “Add a premium tier.”
- “Make the tone more corporate.”
- “Hide the unknowns so it looks confident.”
- A landing page.

Fork it. Improve it. Sell your own work if you build something real. Just do not wrap this README in a course and call it a secret system.

---

## License

**CC0 1.0 Universal.**

Copy it, modify it, distribute it, sell work built with it, remove this README, keep this README, tattoo the trigger on your agent. No attribution required.

See [`LICENSE`](LICENSE).

<div align="center">

---

**FYBM**

*Read the docs. Check the interface. Price the usable result. Keep your money until the mechanism earns it.*

</div>
