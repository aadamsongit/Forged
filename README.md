# Ana — a context-aware design agent, and the portfolio it learns from

**Amber Adamson** · Frontend + agentic engineer · React / Next.js / TypeScript

Most AI-built sites look the same. Ana exists so mine don't.

Ana is a Claude Code agent I designed and use for all design and UI work. She doesn't reach for templates: she builds from **my** design references, learns my taste from every approval and rejection, and renders her work and compares it to the reference before she shows me anything. Context decides the look. The same person in different contexts looks different on purpose.

This repo is the spec-first home for that work: how Ana is built, the design patterns she works from, and the projects behind them. No code yet, by design. The next slices get built here, in the open, with an AI coding assistant in the terminal.

---

## What's inside

| | |
|---|---|
| [`ana/`](ana/README.md) | How Ana works: authority order, taste memory, render-and-compare, and the eval harness that tests her |
| [`design/`](design/patterns.md) | My design patterns: the rules Ana designs by |
| [`case-studies/`](case-studies/README.md) | The shipped work these patterns come from |
| [`SPEC.md`](SPEC.md) | Intent, constraints, acceptance checks |

## How I work

- **Spec first.** Every project has a SPEC: intent, constraints, acceptance checks. Nothing is "done" until the checks pass.
- **Small slices.** One layer per pass, reviewed before the next.
- **Agents with guardrails.** Deterministic checks are kept separate from judgment calls, and agent behavior is tested by an eval harness, not trusted.
- **Context-first everything.** No default look.

## Status

Active. Next slice: Ana's public pattern library, then the portfolio site itself, designed through Ana.
