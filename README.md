# tj-product-knowledge

An LLM-maintained knowledge base for Terang Jakarta — inspired by [Andrej Karpathy's "LLM Wiki" pattern](https://github.com/karpathy). Instead of RAG-style retrieval over raw documents, an LLM agent (Claude Code) reads sources once and compiles them into a persistent, cross-linked wiki that keeps getting richer with every source added.

## Structure

```
raw/        Immutable source material — never edited, only read
wiki/       LLM-maintained markdown pages — entities, concepts, sources, comparisons
CLAUDE.md   Schema: how the wiki is organized and how to maintain it
```

- `wiki/index.md` — catalog of every page in the wiki, organized by category
- `wiki/log.md` — append-only chronological record of every ingest/query/lint pass

## What this covers

A cross-cutting knowledge base for the Terang Jakarta Digital Platform, spanning:

- **Product & business architecture** — scope, roles/access, feature baseline, roadmap, governance, risk (from the Master Business Architecture document)
- **Actual backend implementation** — `tj-api` schema, ticketing/payment/attendance/notification mechanics, known bugs (from dev-ready feature specs and a live codebase audit)
- **Operational SOPs** — per-role workflows and an incident runbook

Several pages exist specifically to reconcile the *aspirational* baseline against what's *actually built* — flagging gaps, corrections, and unresolved product questions rather than assuming the two always agree.

## How this wiki is maintained

Sources go into `raw/`, get read once by the LLM agent, and get compiled into `wiki/` — updating existing pages, adding cross-references, and logging what changed. See `CLAUDE.md` for the full workflow (ingest / query / lint) this repo follows.
