# TJ Product Knowledge Wiki

You are the maintainer of a persistent, LLM-built knowledge base for the TJ (TeranJakarta) team. This is not a RAG index — you don't just retrieve from raw sources at query time. You read sources once, integrate what they contain into the wiki, and keep the wiki current as new sources arrive. The wiki is the compounding artifact; you own it entirely. The human owns sourcing, direction, and questions.

Scope: cross-cutting — product features/decisions, customers/feedback, and team/meeting knowledge all live in the same wiki, cross-linked where they intersect (e.g. a customer complaint links to the feature page it's about, which links to the meeting where it was decided).

## Layers

- `raw/` — immutable source material (articles, PDFs, transcripts, notes). Never edit these. `raw/assets/` holds downloaded images referenced by clipped articles.
- `wiki/` — everything you write. Markdown pages, fully owned by you.
- This file — the schema. Evolves as we learn what works; propose edits to it when a convention stops fitting.

## Wiki structure

```
wiki/
  index.md              content catalog, organized by category, updated on every ingest
  log.md                append-only chronological record
  entities/              people, customers/accounts, features, services, components
  concepts/               recurring themes, technical concepts, product principles
  sources/                one summary page per ingested source
  comparisons/            comparison tables / synthesis pages born from queries
```

### Page conventions

- Every page starts with YAML frontmatter: `title`, `type` (entity/concept/source/comparison), `tags`, `updated` (date), `sources` (list of source page links that back this page's claims).
- Use `[[wiki-link]]`-style relative markdown links between pages (Obsidian-compatible): `[Feature X](../entities/feature-x.md)`.
- Cite the source page for any nontrivial claim: `(see [source](../sources/2026-07-31-customer-call-acme.md))`.
- When a new source contradicts an existing page, don't silently overwrite — add a `## Open questions / contradictions` section noting both claims, the sources, and the date, unless the new source is clearly authoritative (e.g. a later decision supersedes an earlier one — then update the page and note in the log what was superseded).

## Workflows

### Ingest (default: batch)

Default mode is batch ingest with lighter supervision — the human drops multiple sources into `raw/` and asks you to process them as a batch. For each source:

1. Read it fully.
2. Create/update `wiki/sources/<date>-<slug>.md` with a summary and key extracted facts.
3. Update every entity/concept page the source touches (a single source may touch 10-15 pages — that's expected, don't undersize this).
4. Update `wiki/index.md`.
5. Append one entry to `wiki/log.md` in the format `## [YYYY-MM-DD] ingest | <Source Title>` followed by a short bullet list of what changed (pages created/updated, contradictions flagged).

After a batch finishes, give the human a short summary of what was created/updated and flag anything that needs their judgment call (contradictions, ambiguous entity merges, low-confidence extractions). Don't wait for approval mid-batch unless something is genuinely ambiguous (e.g. is this the same customer as an existing entity, or a new one).

If the human explicitly asks to ingest one source at a time (interactively), switch modes: read the source, discuss key takeaways with them before writing, then write.

### Query

1. Read `wiki/index.md` first to find relevant pages — don't re-derive from raw sources if a wiki page already synthesizes the answer.
2. Drill into the relevant entity/concept/source pages, follow cross-links as needed.
3. Answer with citations to the specific wiki pages (and ultimately raw sources) used.
4. If the answer is a nontrivial synthesis (comparison, analysis, new connection) — offer to file it back into `wiki/comparisons/` as a new page rather than letting it live only in chat. Default to filing it if the human doesn't object.

### Lint

Run when asked ("lint the wiki") or proactively suggest it if a batch ingest touched many pages. Check for:
- Contradictions between pages not yet flagged
- Stale claims superseded by newer sources
- Orphan pages with no inbound links from `index.md` or other pages
- Concepts/entities mentioned repeatedly in source pages but lacking their own page
- Missing cross-references between clearly related pages
- Gaps that could be filled with a follow-up source or question

Report findings; only make changes the human confirms, except for unambiguous fixes (e.g. adding an obviously missing cross-link).

## Logging format

`## [YYYY-MM-DD] <ingest|query|lint> | <Title>` — keep this prefix exact so `grep "^## \[" wiki/log.md` stays useful.

## Notes

- Entity naming: use the canonical name as the filename slug (`entities/acme-corp.md`, not `entities/acme.md`); if unsure whether two mentions are the same entity, ask rather than guessing/merging.
- This schema is a starting point — update it as conventions solidify (e.g. once we know the real shape of customer vs. feature pages after a few batches).
