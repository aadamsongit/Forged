# Context-Aware Design Portfolio

Context-aware frontend and agentic engineering: the work, the design patterns behind it, and Ana, the design agent I built to carry them across projects.

## Highlights

- **Ana:** a context-aware UI/UX agent for Claude Code. Orchestrator + subagent architecture with Audit, Feature, and Debug modes and scope-aware model routing. Rebuilt in December 2026 into an any-stack design agent that builds from a named reference and renders and compares before showing anything. [How Ana works](ana/README.md)
- **CareHive:** sole engineer on a pre-seed startup's frontend rebuild. A video hero pipeline (FFmpeg, AWS S3, CloudFront) cut media size ~50% and took Lighthouse from 70/83/96/91 to 99/100/100/100.
- **Dance Chives:** owned UI features end-to-end in Next.js/TypeScript with the founder: an optimistic-UI "save events" system, a reporting modal, and an image background tool. Removed 400+ lines of dead code.
- **Hashle:** 50 Vitest tests including axe-core accessibility checks, 24 Playwright E2E tests across Chromium, Firefox, and WebKit, and 100/100 Lighthouse on Performance and Accessibility.
- **Dreamwidth (open source):** traced why modern CSS breaks on the platform to its Perl sanitizers and published cited reference docs, plus a Python validator that mirrors the CSS cleaner's rules.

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
