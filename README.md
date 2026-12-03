# Amber Adamson

**Frontend and agentic engineer** · React / Next.js / TypeScript

I build context-aware UI and the AI agents that help build it: Claude Code agents with real architecture (model routing, deterministic vs. judgment checks, failure-mode playbooks), spec-driven workflows, and production React/Next.js backed by real test suites. I'm an open-source contributor (Dreamwidth), and I evaluate frontier model output professionally, so I know what good AI-written code looks like and where it breaks.

## Ana

Ana is a context-aware UI/UX agent I designed and built for founder Ben Chi's team, alongside a Git session-hygiene agent. Orchestrator + subagent architecture with Audit, Feature, and Debug modes and scope-aware model routing (Sonnet by default, Opus for large audits, Haiku for memory writes). Deterministic checks are separate from confidence-rated judgment findings, with a strict memory policy so Ana keeps only confirmed preferences.

In December 2026 I rebuilt Ana from a Tailwind auditor into an any-stack design agent: she detects the stack (Tailwind, CSS Modules, plain HTML, sanitized Dreamwidth HTML), reads a cross-project design-taste spec, builds from a named reference, renders and compares before showing, and writes approvals and rejections back.

This repo is the spec-first home for that work: how Ana works, the design patterns she builds from, and the projects behind them.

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

Active.
