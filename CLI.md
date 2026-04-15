GitPKM currently provides two separated workflows:

- Local CLI editing (`pkm.py`)
- Remote GitHub editing (Issue Forms + Actions)

## Local CLI Editing

The local CLI provides commands for creating entity rows and relationship rows.

Current commands:

- `python pkm.py new <dataset> <name> [--id <entity_id>] [--columns col1,col2] [--set key=value]`
- `python pkm.py update <dataset> <id> --set key=value`
- `python pkm.py link <source_id> <target_id> [--table <relation_table>] [--id <row_id>] [--role <role>] [--set key=value]`
- `python pkm.py reprocess-notes`

## Dataset Naming Rule

Dataset names are exact.

The tooling does not singularize or pluralize them for you.

Examples:

- `python pkm.py new person "Alex"` writes to `data/person.csv`
- `python pkm.py new people "Alex"` writes to `data/people.csv`
- `python pkm.py new program "Career Mentorship"` writes to `data/program.csv`
- `python pkm.py new programs "Career Mentorship"` writes to `data/programs.csv`

This same exact-name rule also affects:

- generated note `type`
- inferred foreign-key column names
- default relationship row IDs

## `new`

Create a new entity row and then run note/index automation.

Syntax:

```bash
python pkm.py new <dataset> <name> [--id <entity_id>] [--columns col1,col2] [--set key=value]
```

Examples:

```bash
python pkm.py new person "Alex"
python pkm.py new people "Alex"
python pkm.py new program "Career Mentorship"
python pkm.py new vip_people "Iune Banderas" --columns status,rarity
python pkm.py new people "Alex" --set email=alex@example.com --set status=active
```

Behavior:

- creates `data/<dataset>.csv` if missing
- requires entity tables to have at least `id,name`
- when creating a missing dataset, columns from `--columns` are added
- when creating a missing dataset, field keys from `--set` are also added as new columns
- generates a default ID like `<dataset>_<slug>` unless `--id` is provided
- allows setting any existing entity-table column with repeated `--set key=value`
- creates a baseline note if one does not exist
- reruns generation and index automation

### New Dataset Bootstrap

When the dataset does not exist yet:

- `--columns` defines initial columns
- keys used by `--set` are also created as columns

When the dataset already exists:

- `--set` and `--columns` keys must match existing columns

Example with explicit ID:

```bash
python pkm.py new person "Alex" --id person_alex
```

## `update`

Update an existing entity row by ID.

Syntax:

```bash
python pkm.py update <dataset> <id> --set key=value
```

Examples:

```bash
python pkm.py update people people_alex --set email=alex@example.com
python pkm.py update game_disc disc_cusa --set game_title_id=game_title_13_sentinels --set status=released
```

Behavior:

- requires the target dataset and ID to already exist
- rejects unknown columns
- supports updating in-table foreign-key columns such as `*_id`
- reruns generation and index automation when data changes

## `link`

Create a relationship row between two existing entity IDs.

Syntax:

```bash
python pkm.py link <source_id> <target_id> [--table <relation_table>] [--id <row_id>] [--role <role>] [--set key=value]
```

Examples:

```bash
python pkm.py link person_alex program_career_mentorship --table participation --role mentor
python pkm.py link person_alex org_learning_hub --table affiliation --set status=active
```

Behavior:

- verifies both IDs already exist in CSV data
- uses the exact dataset names of those IDs to derive foreign-key columns
- writes to the explicit relationship table passed with `--table`, or tries to infer one existing matching table if `--table` is omitted
- appends any extra fields from `--role` or repeated `--set key=value`
- reruns generation and index automation

If the relation table does not yet exist, the CLI creates it with:

- `id`
- `<source_dataset>_id`
- `<target_dataset>_id`
- any extra fields you passed

Example created row:

```csv
id,person_id,program_id,role
participation_person_alex_program_career_mentorship,person_alex,program_career_mentorship,mentor
```

## When Link Tables Are Useful

Use direct foreign keys on entity tables for simple one-to-one and one-to-many relationships.

Use link tables when the relation itself needs data.

Typical cases:

- many-to-many relationships
- role/date/status/source/confidence metadata
- relationships that need their own stable ID
- relationships involving more than two entities

## `reprocess-notes`

Re-render all note headers and generated blocks from current CSV tables.

Syntax:

```bash
python pkm.py reprocess-notes
```

Use this after schema or data changes when you want to refresh note frontmatter and generated sections in one pass.

## Remote GitHub Editing

Use GitHub Issue Forms when editing from GitHub web UI.

### GitHub Issue Forms

For remote editing in GitHub, use issue forms instead of manual CSV edits.

Available forms:

- Add Entity
- Add Relationship
- Update Entity

Workflow behavior:

- each form adds a label (`pkm:add-entity` or `pkm:add-link`)
- if labels do not exist yet, the workflow creates them automatically
- each issue request is processed once on open (no duplicate run from self-applied labels)
- automation is repo-gated by file `.github/pkm-issue-ops.enabled`
- request type is detected by label, issue title prefix, or form body sections
- the workflow parses the issue body
- it runs the equivalent CLI command (`pkm.py new`, `pkm.py link`, or `pkm.py update`)
- the workflow runs the full automation pipeline (`generate_pages`, `build_indexes`, `update_readme_directory`, `validate`)
- changes are committed directly to the default branch
- processed issues are automatically closed
- if request type cannot be recognized, the workflow adds an explanatory issue comment instead of silently skipping
- only repository maintainers (`OWNER`, `MEMBER`, `COLLABORATOR`) may trigger the automation

Repository targeting:

- Issue forms are visible only from the repository default branch.
- Official/code repository: keep the issue templates off the default branch.
- Implementation repositories: put the issue templates on the default branch if you want the forms visible there.
- If you prefer a separate implementation branch, you can make that branch the default branch for that repository.
- The `.github/pkm-issue-ops.enabled` file only gates automation, not form visibility.

Recommended setup used by this project:

- Keep `main` as the official branch without issue-form templates.
- Keep `issue-ops` as the implementation branch with issue templates and workflow files.
- Set the implementation repository default branch to `issue-ops` so forms are visible there.

Sync workflow:

- Merge or rebase `issue-ops` on top of `main` after each stable release.
- Prefer merge if you want lower maintenance risk for workflow/template history.
- Prefer rebase if you require linear history and can resolve conflicts consistently.

Permission requirement:

- workflow needs write access to repository contents and issues
- if default branch is protected, allow this workflow to push or use an exception policy

Runtime note:

- workflow sets `FORCE_JAVASCRIPT_ACTIONS_TO_NODE24=true` and uses `actions/github-script@v8`.

Field rules:

- Additional Fields must be one `key=value` pair per line
- for existing datasets, keys must match existing CSV columns
- for new datasets, columns can be defined via Dataset Columns and/or derived from Additional Fields keys
- source and target IDs in relationship forms must already exist
