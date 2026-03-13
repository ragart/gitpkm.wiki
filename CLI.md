# CLI

GitPKM currently provides a small CLI for creating entity rows and relationship rows.

Current commands:

- `python pkm.py new <dataset> <name>`
- `python pkm.py link <source_id> <target_id> [--table <relation_table>] [--id <row_id>] [--role <role>] [--set key=value]`

## Dataset Naming Rule

Dataset names are exact.

The tooling does not singularize or pluralize them for you.

Examples:

- `python pkm.py new person "Salva"` writes to `data/person.csv`
- `python pkm.py new people "Salva"` writes to `data/people.csv`
- `python pkm.py new program "Mentorship"` writes to `data/program.csv`
- `python pkm.py new programs "Mentorship"` writes to `data/programs.csv`

This same exact-name rule also affects:

- generated note `type`
- inferred foreign-key column names
- default relationship row IDs

## `new`

Create a new entity row and then run note/index automation.

Syntax:

```bash
python pkm.py new <dataset> <name>
```

Examples:

```bash
python pkm.py new person "Salva"
python pkm.py new people "Salva"
python pkm.py new program "THU Mentorship"
```

Behavior:

- creates `data/<dataset>.csv` if missing
- requires entity tables to have at least `id,name`
- generates a default ID like `<dataset>_<slug>` unless `--id` is provided
- creates a baseline note if one does not exist
- reruns generation and index automation

Example with explicit ID:

```bash
python pkm.py new person "Salva" --id person_salva
```

## `link`

Create a relationship row between two existing entity IDs.

Syntax:

```bash
python pkm.py link <source_id> <target_id> [--table <relation_table>] [--id <row_id>] [--role <role>] [--set key=value]
```

Examples:

```bash
python pkm.py link person_salva program_thu_mentorship --table participation --role mentor
python pkm.py link person_salva org_thu --table affiliation --set status=active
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
participation_person_salva_program_thu_mentorship,person_salva,program_thu_mentorship,mentor
```

## When Link Tables Are Useful

Use direct foreign keys on entity tables for simple one-to-one and one-to-many relationships.

Use link tables when the relation itself needs data.

Typical cases:

- many-to-many relationships
- role/date/status/source/confidence metadata
- relationships that need their own stable ID
- relationships involving more than two entities

## Not Implemented Yet

Query commands are intentionally deferred until a fully generic query contract is defined.