---
name: scratch-from-reference
description: Guides greenfield implementation learned from a reference codebase without copying expression—spec-first workflow, forbidden practices, and self-review checks. Use when building a separate product or tool while only using this or another repo for concepts, not source.
---

# Scratch-from-reference (learn only, ship original)

Use this skill when the team **learns from a reference repository** (including this Warp monorepo) but **ships a fully independent codebase**: own architecture, own UI, own style, and **no incorporation of copyrighted expression** from the reference.

This is **process guidance**, not legal advice. For high-stakes products, involve counsel.

## When to use

- Starting or continuing a **new repo** or major greenfield subsystem.
- Any milestone where the risk is **accidental similarity** to a reference implementation you have read.

## Core principle

**Copyright protects expression, not all knowledge.** Reading to understand behavior or algorithms, then **writing fresh code** from **your product spec**, is the intended path. **Copying or trivially rewriting** reference source, comments, strings, tests, or distinctive structure is not.

## Workflow (recommended order)

1. **Capture requirements** in your own words (user stories, acceptance criteria, non-goals).
2. **Write a technical spec** for *your* system: modules you need, data models, APIs, error handling—grounded in requirements, not in “what file X does in the reference.”
3. **Implement with the reference closed** (or only non-expressive docs: public RFCs, vendor API docs). Avoid side-by-side reimplementation of the same files.
4. **Review diffs** with the guardrail questions below before merge.

## Forbidden (high risk)

- Paste or import **reference source** into the new project (including “lightly edited” versions).
- **Port file-by-file** following the same order, same unusual helper split, and same identifier choices where alternatives exist.
- Reuse **distinctive user-visible strings** (errors, labels, onboarding copy) from the reference unless they are generic phrases.
- Copy **large comment blocks**, **license headers** from unrelated files, or **test fixtures** that are clearly original to the reference.
- “Extract to library” **chunks of the reference app** and vendor them into your product as if they were a third-party package.

## Allowed

- **Public specifications** (protocols, file formats, platform APIs): implement against the **published** contract; use **your** naming and internal shapes.
- **Generic patterns** common across many codebases (e.g. event loop, CRUD layout) expressed in **your** code.
- **Third-party dependencies** with licenses compatible with your distribution model.

## UI and branding

- Define **your own** design tokens, typography scale, spacing, and components.
- Do not recreate **signature layouts, illustrations, or marketing visuals** from the reference product. **Interaction patterns** that are ubiquitous in the category are fine; **distinctive** sequences are not.

## Self-review checklist (before merge)

Answer **no** to shipping if any are true:

- Could a reviewer reasonably believe this file was **adapted from a specific reference file** (structure + naming + flow)?
- Are there **verbatim or near-verbatim** multi-line segments matching the reference (code or prose)?
- Did we implement by **translating** reference sources line-adjacent instead of from our spec?
- Does our **module graph** unnecessarily mirror the reference where our requirements do not force it?

## Cursor rules

Pair with the project rule **Original implementation only** in `.cursor/rules/original-implementation-guardrails.mdc`. In a greenfield-only repo, consider setting `alwaysApply: true` on a copy of that rule.

## If the user asks to “match Warp” or another product

- **Match behavior** at the level of **your spec** and **external standards**, not at the level of **their source tree**.
- If true interoperability is required, cite **the spec or API doc**, not an internal reference file, as the source of truth.
