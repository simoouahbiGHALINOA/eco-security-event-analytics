# Prisma database

This repository owns an isolated logical MongoDB database. Use a unique database name for each environment and repository; do not point this repository at another project's database. The schema defines security-event records and links them to the ecosystem with `ecosystemProjectId`.

## Connection and validation

Set `DATABASE_URL` in the deployment platform's secret manager. Never commit credentials or use production URLs in CI. CI validates the schema with a non-production local URL; this does not provision or connect to a live database.

Validate locally with:

```sh
npx --yes prisma@5.22.0 validate --schema prisma/mongodb/schema.prisma
```

Do not apply `db push` or migrations to production until the target is reviewed and backed up. Store only this service's data here; connect to other ECO-SYS services through APIs or events and stable project identifiers, not database joins. This documentation does not alter the repository's existing license.
