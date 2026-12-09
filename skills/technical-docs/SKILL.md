---
name: technical-docs
description: Use when writing, restructuring, or reviewing technical product documentation (guides, API reference, README/docs sites, VitePress/Docusaurus pages) — modeled on vuejs.org conventions
---

# Technical Docs

Rules distilled from vuejs.org. Guide teaches, reference looks up. Never mix.

## Architecture

- Navigate by intent: Quick Start, Guide, Reference, Examples, Troubleshooting/Errors. Community/legal elsewhere.
- Guide = narrative, simple to advanced. Name sections by depth: Essentials, X In-Depth, Best Practices, Extras (internals, rationale, FAQ).
- Reference = exhaustive contract, grouped by area, not alphabet. Never explain concepts there; never list every option in the guide.
- Link both ways: guide links to the reference anchor on first mention; reference opens with one "See also" box pointing to the guide chapters.
- One concept per page, noun-phrase title. Split when a page has about 8+ H2s on unrelated sub-concepts.
- Absolute links across sections, relative links between siblings. Link first use of a term per page, not every use.
- Pin heading anchors (`## Title {#title}`) so renames keep deep links.
- Tag availability in the heading (`<sup>3.5+</sup>`), not inline asides.

## Guide page shape

1. H1, then 1-3 sentence definition or motivating problem. No preamble.
2. Prerequisite as one-line blockquote on non-basic pages.
3. H2s ordered: Basic example, Variations, Details, Caveats/Best practices.
4. Pitfalls get a named heading plus a small failing snippet. Rule title, short why.
5. Ending: nothing by default. Closing text only at tier boundaries ("end of Essentials, build something, next: X") or onboarding forks (3 intent-labeled choices).

## Prose

- Motivation before mechanism: show pain, then feature, then "same example, refactored".
- Short plain sentences, 1-4 sentence paragraphs. "We" in guides, "you" for instructions. No hype, few adjectives.
- Say what, then why/when.
- After each example, 1-2 sentences interpreting it. Suggest an experiment when useful.
- Bold at most one must-not-miss sentence inline instead of a callout.
- One name per concept everywhere. Link platform concepts to MDN instead of re-explaining.
- Prose is shared across flavors (e.g. Vue/React); only code differs.

## Code samples

- Minimal, one concept each, realistic names (no foo/bar). Include imports so it copy-pastes.
- Show every file the sample depends on when it matters to understand it (imported component, handler, setup file, config). Group related files in a `::: code-group` so each file is a tab named by its fence title (```ts [handlers.ts]); label standalone blocks with their file name too. Skip files that are obvious or irrelevant.
- Progressive: tiny, then evolved. Show wrong form next to right form.
- Comments only on non-obvious lines, short. Show results as trailing comments (`// 0`).
- Highlight the discussed lines in long blocks. Link a runnable playground when available.
- Use `code-group` tabs for related files and for short orthogonal choices like package managers. Pick one default flavor per page.
- Ratio: about 1 code block per 2-3 short paragraphs in guides; one example per API entry.

## Reference entry template

Same fields, same order, omit rather than rename:

```md
## name() {#name}

One-line verb-first summary (Takes / Registers / Returns ...).

- **Type** full signature, overloads commented
- **Details** semantics, edge cases, sibling alternative linked inline
- **Example** lead-in label per example
- **See also** guide links
```

State page-wide constraints once at the top, not per entry.

## Callouts

Rare: 0-2 per page, 4-8 only on the longest. Never hold ordinary explanation.
- tip: optional enhancement. warning: footgun. danger: data loss/security. info: context (version, see also). details: long optional depth.
- Custom titles name the job (`:::info See also`).

## Review checklist

Correct vs code · concise yet clear · no bloat (filler, repeats, marketing, redundant examples) · structure (right page, order, anchors, no duplicate pages) · reference fields consistent · callouts earn place · terms consistent.
