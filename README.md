# iso24229/proposals

Public submission queue for **ISO 24229** register entries. Anyone with
a GitHub account may open a proposal here.

## How it works

1. **You submit** a proposal using the [system-code proposal form](../../issues/new?template=system-proposal.yml).
2. **The Registration Authority (RA)** reviews it for completeness and posts any clarifying questions as comments on your issue.
3. **The Advisory Group (AG)** deliberates privately and votes. (The deliberation itself happens in a separate private repo; only the outcome is posted here.)
4. **The decision** is posted as a comment on your issue:
   - **Approved** — the system is imported into the register with `registrationStatus: proposed`. After a public review period, the AG transitions it to `accepted`.
   - **Not accepted** — no register entry is created. The issue is closed and locked.

You'll be `@mentioned` on every status change so you get a GitHub notification. No email or external account needed.

## What you'll need before submitting

- **A defining reference** — the authoritative document that specifies your system (e.g. a published romanization table). Title, publisher, date, URL if available. Drag-and-drop a PDF or image excerpt of the relevant pages into the form to help the AG verify the rules.
- **Three independent public sources** demonstrating actual use of the system. These must be independent of both the authority and you (the submitter). Library catalogues, gazetteers, academic publications, government style guides, and software localisation projects are typical examples. Each source needs title, URL or citation, and a one-sentence description of how it uses the system.
- **Authorization** — if you're proposing for an approved authority (ALA-LC, BGN/PCGN, UN, etc.), you must be the authority itself or an authorized representative. If you're not, propose under the **Varia (`Var`)** authority instead, or propose a new authority alongside the system.
- **A complete system identification** — ISO 639 source language, ISO 15924 source and target scripts, an identifying segment (year/version), a human-readable name, and a one-sentence abstract.
- **Example conversions** — at least one `<input> → <output>` pair so the AG can verify the rules are well-defined.

## Repository layout

```
.github/
  ISSUE_TEMPLATE/
    system-proposal.yml   # the structured submission form
    config.yml            # disables free-form "blank" issues
  workflows/
    mirror-to-decisions.yml   # auto-forwards ready proposals to AG
README.md                  # this file
```

## Maintenance

This repo is intentionally minimal. The form is hand-edited when the
schema changes; the workflow is set-and-forget. No external services,
no glue, no Google accounts.
