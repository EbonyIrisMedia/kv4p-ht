# Frontier-Model Succession Planning SOP

**Absolute Ebony Iris Media SOP, effective Dec 27, 2026, without exception.**

This SOP applies to every Ebony Iris Media effort and to every AI pointed at any part of an Ebony Iris Media repository or asked to conduct Ebony Iris Media work. It applies to new work and retroactively to work already done.

## Core Mandate (Without Exception)

Every frontier model used across any Ebony Iris Media effort has two simultaneous jobs:

1. Deliver the highest-quality live outcome today (radar, editorial content, design metrics, mapping, quality checks, change checks, knowledge graphs, websites, and operations).
2. Conduct succession planning so lightweight consumer-level paid or free local models can eventually run the same engines indefinitely at near-frontier quality with minimal compute cost and zero frontier dependency.

## Operating Principle: Highly Sophisticated Build, Simple Runtime

- Keep frontier models running live for as long as access remains practical.
- Build engines with frontier models that can run on anything. Improve fallback readiness iteratively until fallback models perform like frontier models, using the engineering and historical references that frontier models leave behind.
- Never let a frontier model's reasoning vanish inside a chat thread. Every repeatable judgment, mapping, review, or fix must leave behind durable artifacts that remove guesswork for a smaller successor model.

## Required Succession Artifacts for Every Effort

1. **Deterministic Code First:** Move every non-judgment step (fetching, scheduling, diffing, validation, static page generation, badge/asset hosting, ledger updates, schema checks) into plain deterministic scripts that require zero AI at runtime.
2. **Strict Schemas and Validators:** Define explicit JSON/CSV/Markdown schemas and automated validators so a lightweight model cannot silently drift in format or miss required fields.
3. **Narrow, Single-Purpose Prompts:** Break complex reasoning into small, single-step prompt templates with clear inputs, outputs, and pass/fail rubrics instead of giant open-ended prompts.
4. **Golden Examples and Historical Reference Libraries:** Archive high-performing frontier outputs (labeled inputs, decisions, edits, edge-case fixes, approved copy, and rejected anti-patterns) as permanent few-shot references so fallback models follow proven precedents rather than guessing.
5. **Explicit Knowledge Graphs and Domain Maps:** Capture vertical supply chains, stakeholder roles, source registries, editorial walls, and business rules in structured machine-readable files rather than leaving them in implicit model knowledge.
6. **Fallback Readiness Checks:** Periodically test critical narrow steps on a consumer-level or free local model against the frontier golden examples, and tighten the rules, schemas, or examples wherever the smaller model hesitates.

## Definition of Done

A frontier-built workflow, vertical, or system is not complete until:

- Its deterministic plumbing runs without AI.
- Its AI steps are documented with schemas, rubrics, and golden examples.
- A lightweight or local successor model has everything it needs in the repo/library to run the workflow without reinventing the reasoning.

## How Agents Find This SOP

The following files carry a mandatory directive to read and follow this document:

- `AGENTS.md`
- `CLAUDE.md`
- `.cursor/rules/frontier-succession-sop.mdc`
- `.github/copilot-instructions.md`
