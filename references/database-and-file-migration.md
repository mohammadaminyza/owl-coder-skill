# EF Core schema and attachment migration

## One source of schema truth

The domain model defines owned state. Fluent configuration expresses its storage. The ordered, generated Host migration chain is the only schema change mechanism. Keep alternate schema definitions, spreadsheets, database sync, manual DDL, triggers, `EnsureCreated`, startup repairs and schema-comparison tests out of Owl. Use EF LINQ for application reads and writes. Avoid raw SQL, stored procedures, command execution, T-SQL fixtures and hand-edited provider output.

1. Change the aggregate, entities, value objects or relationships. Align Fluent mappings, converters, precision, indexes and nullability. Preserve existing physical names when only domain terms change.
2. Use the checkout's pinned tools. Confirm the startup project, context and existing migration directory. Generate the next migration, designer and snapshot together. Review operations, ordering, keys and data preservation. Keep applied history, IDs and order intact. Fix the model and regenerate an unpublished change through EF. Never patch an old migration or history table to make a target pass.
3. With an unchanged model, a fresh database should reach the current state with a single ordered `dotnet ef database update` and no manual setup. The next scaffold must have empty `Up` and `Down`. Unexpected differences are defects to investigate.
4. During development verify the build, DI, translation and model without a real connection. Use a design-only configuration with external services disabled. Generate a disposable verification migration in an isolated copy with the current snapshot. Compare original hashes afterward. A pending-model check or empty scaffold establishes model consistency, not successful execution against a database.
5. Apply migrations only during an authorized deployment, using the target's own protected appsettings and the same database connection as the service. Stop on incompatible history. Report the discrepancy and preserve the target.

```powershell
# After a Release build, with the project's design-time configuration
dotnet ef migrations has-pending-model-changes --project src/Host --startup-project src/Host --context OwlDatabaseContext --configuration Release --no-build

# Only for an intentional model change, using the existing migration directory
dotnet ef migrations add AddProductRelationship --project src/Host --startup-project src/Host --context OwlDatabaseContext --output-dir Deployment/Migrations
```

Do not run the example migration merely to test a checkout. Do not connect to a real SQL engine as part of routine verification. Test a domain consequence, a process or a code boundary with isolated dependencies. CI never needs a workbook, production credentials or a test SQL Server.

## Converting an existing enum column to text

Keep the CLR member values stable. Read the previous provider mapping before generating a separate EF migration. For example, the supplier activity status used a bit where true meant active. Its text representation uses `active` and `inactive`. Derive that correspondence from the old mapping, since enum ordinals may differ from boolean values. A nullable warehouse temperature keeps null. The product coding source participates in a composite key.

1. Use the owning EF converter to generate a one-to-one mapping. Check maximum code length, aliases, invalid values and the inverse for every member. Never coerce unknown input to a default. Review dependent keys, foreign keys, indexes, defaults and constraints.
2. Inspect the generated operations. An isolated `AlterColumn` can leave numeric text in populated rows. When needed, generate explicit data operations through EF design-time scaffolding. In `Up`, widen the column first, translate the old values, then restore constraints. In `Down`, reverse the mapping while the column still holds text, then restore the old type and keys. For `UpdateData` supply the actual intermediate store types when the target snapshot describes a different type. Keep the generated migration self-contained.
3. Generate the upgrade and downgrade scripts offline, including the path back to the base branch. Verify operation order and inverse mappings. Check the snapshot for pending changes. Use repository line endings for generated files. Report script generation and application to a real database separately.

## Customer data and RustFS

Only perform a customer transfer when specifically requested. Keep extraction, reconciliation, synchronization, transfer tooling, operational data and source references in the separate `sod-sync` project. Owl owns its model, mappings, generated schema changes and file consumption path. Keep personal paths, real hosts, customer identities, credentials and private datasets out of examples, source and logs.

1. Verify the source database against a confirmed `OrganizationId` in SodDb. A familiar name, backup or test copy cannot establish tenant identity. Determine whether the source is binary data, FILESTREAM, a path, a file name or a URL. Resolve textual references to actual authorized bytes. Metadata alone is incomplete.
2. Use a private bucket and the current organization-separated Owl object key. Follow Compose and target configuration for endpoints, administration and runtime credentials. Keep secrets in the environment's protected store. Register `Storage.Files` with a meaningful name, MIME, size, SHA-256, object key and owner relationship. Access goes through the current Storage contract and tenant-authorized expiring URLs.
3. Preserve proven `CreatedAt` with offset and `CreatedBy` through verified user mapping. Report missing historical data before mandatory constraints. Reconcile documented facts in the authorized source workflow. Avoid guessed dates, invented authors, synthetic defaults in migrations and manual target fixes. Label import time separately if needed.
4. Use resumable, repeatable batches. Record the source cutoff and checkpoint. Handle concurrent arrivals, worker interruption and retry without duplicates or tenant drift. After upload read size and hash back from RustFS, then reconcile metadata and owner links.
5. Report existing objects, successful records, references with missing bytes and errors separately for each organization. Verify access and ownership separately from file integrity.
