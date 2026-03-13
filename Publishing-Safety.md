# Publishing Safety

Use this checklist before publishing PKM data or example content.

## Privacy Checklist

- Remove personal names, emails, phone numbers, addresses, and private organizations.
- Replace sensitive entity IDs with neutral examples.
- Verify note frontmatter IDs and links do not expose private entities.
- Regenerate indexes after redaction.
- Review Git history if the repository was previously private.

## Public Export Path

GitPKM includes an optional export script:

```bash
python scripts/export/export_public_snapshot.py
```

You can choose how note references to private IDs are handled:

```bash
python scripts/export/export_public_snapshot.py --note-policy redact
python scripts/export/export_public_snapshot.py --note-policy drop
```

You can also exclude private attachment files using a denylist:

```bash
python scripts/export/export_public_snapshot.py --private-files export/private_files.txt
```

By default it reads private IDs from:

- `export/private_ids.txt`

And private file patterns from:

- `export/private_files.txt`

And writes a filtered snapshot to:

- `public-export/`

## How Redaction Works

- CSV rows are removed when `id` is private.
- CSV rows are removed when any foreign key references a private ID.
- Notes with private IDs are excluded.
- With `--note-policy redact` (default), wiki links to private IDs are replaced with `[redacted]`.
- With `--note-policy drop`, any note containing a wiki link to a private ID is excluded.
- Non-markdown files linked from exported notes are copied into the same relative path under `notes/` in the export.
- Attachment files matching `export/private_files.txt` patterns are excluded.
- `notes/indexes` is excluded so indexes can be regenerated from filtered data.

## Recommended Publish Flow

1. Add private IDs to `export/private_ids.txt`.
2. Run export script.
3. Run pipeline in exported copy.
4. Review output manually.
5. Publish only the exported snapshot content.
