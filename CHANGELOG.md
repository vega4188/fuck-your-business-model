# Changelog

## 0.2.0
- Behavior tests T1 to T7 passed (sell mode, walled sources, paywall request, prompt injection, user-supplied material, worth-paying case, vague input).
- Test log anonymized by category.
- License set to CC0 1.0 Universal. No attribution required.
- Added principles: method not content, interfaces before interiors, equivalence not resemblance, small artifacts, closed is not smoke.
- Split F2 into F2a (observable interface) and F2b (inferred mechanism).
- Added explicit negative triggers.
- Added price rules (date, plan, taxes, promo, source) and cost per usable result.
- Added equivalence tests; tests needing spend or accounts are proposed, never executed.
- Replaced "what to keep paying for" with a "when paying buys real time" criterion.
- Added prompt-injection rule for fetched pages.
- Added walled-source rule and language rule.
- Added `awesome-*` lists as "third party (index)" source type.
- Added anonymized test log with four own-use cases.
- Added pending-tests run: sell mode, walled case, paywall refusal, injection, user source, worth-paying case, vague input.
- Kept two modes (`own-use`, `sell`); no separate checklist files.

## 0.1.0
- Initial skill: two-part output (autopsy + plan), pipeline F0 to F8, six layers, confidence levels, limits, quality gate.
