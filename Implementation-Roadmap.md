# Implementation Roadmap

This roadmap focuses on a reusable model and workflow that can be applied in any PKM repository.

## Phase 1: Define the Model

1. Choose entity tables (for example: people, organizations, programs).
2. Choose relationship tables (for example: participations, releases).
3. Define stable ID conventions.
4. Define required columns for each table.
5. Define how Markdown notes map to entity IDs.

Deliverable:

- A clear schema and ID contract documented in one place.

## Phase 2: Define the Automation

Implement scripts with clear responsibilities:

- `scripts/automation/generate_pages.py`: create and update generated sections in entity notes.
- `scripts/automation/build_indexes.py`: generate index pages from relationship data.
- `scripts/automation/resolve_links.py`: convert `@entity_id` references to wiki links.
- `scripts/quality/validate.py`: verify schema rules, foreign keys, links, and generated consistency.

Deliverable:

- Deterministic scripts that are safe to run repeatedly.

## Phase 3: Define the Workflow

Daily sequence:

1. Update CSV and Markdown files.
2. Run link resolver and index/page generation.
3. Run validation.
4. Commit and push.

Recommended pre-commit sequence:

```bash
python scripts/automation/resolve_links.py
python scripts/automation/generate_pages.py
python scripts/automation/build_indexes.py
python scripts/quality/validate.py
```

## Phase 4: Package for Reuse

1. Add clear setup and quickstart docs.
2. Add example dataset.
3. Add CI checks running the same validations.
4. Add contribution guidelines.

Deliverable:

- A reproducible repository that others can clone and use.

## Notes

- Your own PKM vault is one implementation of this model.
- The published repository is the reference implementation of the model and workflow.
