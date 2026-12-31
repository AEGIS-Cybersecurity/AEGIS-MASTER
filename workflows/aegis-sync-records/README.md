# AEGIS_SYNC records

This directory stores historical records of actual AEGIS_SYNC executions. Do not create a record merely because documentation changed.

Use a descriptive filename such as `SYNC-0001-YYYY-MM-DD.md` after the workflow has been fully executed. The record must include:

```markdown
# AEGIS_SYNC SYNC-####

- Date: YYYY-MM-DD
- Git revision: <exact revision>
- Scope: <repositories, products or documents>
- Verification status: <result>

## Documents reviewed

- <document>

## Decisions reviewed

- <ADR or decision>

## Changes made

- <change or None>

## Open issues

- <issue or None>
```

The record must be factual. Do not claim a document was reviewed, a decision was reconciled or a revision was checked unless it actually happened.
