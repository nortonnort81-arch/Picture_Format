# Picture_Format

A mobile app that scans a photo of a physical document into a soft copy, exporting to PDF, DOCX and Excel.

## Agent skills

Matt Pocock's skills are installed in `.claude/skills/` (copied from [mattpocock/skills](https://github.com/mattpocock/skills), MIT licence). `skills-lock.json` records the source commit. Update with `npx skills@latest update -p`.

### Issue tracker

Issues and specs are tracked in this repo's GitHub Issues. See `docs/agents/issue-tracker.md`.

### Triage labels

The five default labels: `needs-triage`, `needs-info`, `ready-for-agent`, `ready-for-human`, `wontfix`. See `docs/agents/triage-labels.md`.

### Domain docs

Single-context: one `GLOSSARY.md` and `docs/adr/` at the repo root, created when first needed. See `docs/agents/domain.md`.

### Research

`docs/research/README.md` summarises cited research on the scan → OCR/layout → PDF/DOCX/Excel pipeline. Read it before `/grill-with-docs`, `/grilling` or any design discussion, and treat it as the reference for options and facts. Decisions go in ADRs, not there.
