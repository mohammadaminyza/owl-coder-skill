# Behavioral verification for Owl

## Start with the failure the test should catch

Write down the initial state, organization and actor, action, observable result and expected data effect. Derive the matrix from the actual contract and domain policy. Include success, boundary values, invalid input, missing permissions, duplicate requests, refresh, partial failure and concurrency when relevant. Use xUnit `[Theory]` whenever a behavior varies by input, status or transition. Declare values above the test in `[InlineData]` or use `[MemberData]` with `TheoryData` for typed IDs, values and combinations. Reserve `[Fact]` for one fixed behavior. A sequence of actions can still be a theory.

Use a fixture for dependencies and shared identity. Create aggregates and values through their public factories. Keep raw text in parser cases and actual user input fixtures. Supply statuses using enum members. Never erase events during setup or assertion. Inspect the complete ordered sequence, retain the original event for a rejected operation, or capture a snapshot and compare it with the full sequence afterwards. Only the unit of work clears dispatched events. See [the reassignment theory](catalog-brands.md).

When replacing an old test, identify its real business assertion first. Rebuild useful coverage with typed inputs, public behavior and in-memory dependencies. Record the coverage difference. Do not weaken assertions, silently skip failures or count a provider check as business coverage.

| Level | What it establishes | Example |
| --- | --- | --- |
| `tests/Unit/<Module>` | Value-object constraints, domain rules, transitions and rejection effects | Reject an invalid price or format. An invalid transition preserves state and emits no event. |
| `tests/Integration/<Module>` locally | Multi-step coordination, permissions, idempotency and intermediate failure with in-memory substitutes | An eligible company selection grants scoped access. A removed membership receives no token. |
| Local HTTP contract | Binding, enum naming, authorization, cancellation and response shape without an external service | An aborted request does not produce HTTP 500. |
| Requested browser E2E | User-visible behavior in an explicitly authorized environment | Company selection, session handling or recovery after an edit conflict |
| `tests/Architecture` | Structural rules for code and dependency direction | ProjectBoundaries checks references. SourceLayout checks feature and role folders, model naming without Dto or DTO, unique shared typed IDs, Catalog enums, event contracts, EF configurations and HTTP registration. |
| Performance | Reproducible measurements with comparable inputs | Separate agent queue time from actual stage work and cache effects. |

Do not test physical table or column names, provider implementation details or the infrastructure itself. Avoid database creation, SQL fixtures, schema comparison, workbook fixtures, migration tests and a running Redis or external service. Check wiring by reviewing code, building and resolving DI. If translation matters, stop at an offline EF translation check before any connection opens. For model work follow the [isolated EF checks](database-and-file-migration.md). Never describe model consistency as proof of a real upgrade.

## Check events, optional reactions and concurrency

- For every state change, assert the result and the ordered sequence of events, including changes without a status transition. Verify event sourcing by rebuilding state with no application subscribers. Record gaps when durable replay cannot be demonstrated. For a separate integration, check delivery and idempotent redelivery independently.
- For a lock, reproduce the competing operations with controlled dependencies. Show the race condition and verify that unrelated resources can proceed. Two stock count openings in one warehouse compete while another warehouse remains independent. Avoid adding a locker, handler or mock solely to satisfy an example.

## Test factories at the right level

The proposed code factory accepts external text. These input rows exercise actual digit forms. The separate fixed identity test covers the one invalid empty GUID. Neither needs a repository.

```csharp
[Theory]
[InlineData("\u06F0\u06F1\u06F2", "12")]
[InlineData("\u0660\u0661\u0662", "12")]
[InlineData("0012", "12")]
[InlineData("0", "0")]
public void CreatesCanonicalCode(string input, string expected) =>
    Assert.Equal(expected, BrandCodingCode.Create(input).Value);

[Fact]
public void RejectsAnEmptyIdentity() =>
    Assert.Throws<InvalidArgumentToCreateValueObjectException<BrandId, Guid>>(
        () => BrandId.Create(Guid.Empty));
```

## Example scenarios

Exercise the real utility in a domain-only unit test. Verify application service bindings separately in a local DI check.

```csharp
[Theory]
[InlineData(null, "1")]
[InlineData("009", "010")]
[InlineData("99", "100")]
public void CategoryCodePreservesItsWidth(string? last, string expected)
{
    Assert.Equal(expected, NumericCodeSequence.SuggestNext(last, ProductCategoryCode.MaxLength));
}

[Fact]
public void CategoryCodeStopsAtItsLimit()
{
    var last = new string('9', ProductCategoryCode.MaxLength);
    Assert.Null(NumericCodeSequence.SuggestNext(last, ProductCategoryCode.MaxLength));
}
```

- Test at least one valid value and each relevant boundary. Assert exception type and meaningful context. For exposed input verify a representative 400 and stable problem code without a raw exception or technical details.
- For stock commands check [pipeline ordering and failure paths](octopus-patterns.md) with in-memory collaborators. Keep domain tests independent of the Application assembly.
- For customer registration vary parent existence and organization, active trade class, person versus legal party, duplicate code and cancellation. Assert no mutation, event, upload or commit on rejection.
- For pricing cover a foreign owner, repeated draft and accepted creation producing exactly one event. For media edits retain an existing document without recreating it, remove an omitted file once and reject an invalid primary index before upload.
- For cross-module changes verify contract injection, access scope, role, invalid references, old revisions, dependency direction and retry. Simulate concurrent writers with independent in-memory state. Distinguish a valid empty history from an inaccessible record.

## Execution and proof

Start from `tests/README.md` and the relevant manifests. Select commands that exercise the change. Use `--no-restore` after a verified offline restore and `--no-build` only against current artifacts.

```powershell
dotnet build Owl.slnx -c Release --no-restore -p:BuildClientApp=false
dotnet test Owl.slnx -c Release -p:BuildClientApp=false
dotnet test tests/Architecture/Architecture.Tests.csproj
npm --prefix src/Host/ClientApp run typecheck
npm --prefix src/Host/ClientApp run test:unit
npm --prefix src/Host/ClientApp run build
```

Run architecture checks after moving or renaming types. Use isolated process and architecture suites locally. CI runs compilation and .NET and Next.js unit suites. Browser testing is separate. Use it when requested for a real user flow in a permitted fixture. See `tests/E2E/ClientApp/specs/identity.spec.ts` and the [task-specific use cases](use-cases.md).

Report the SHA or working tree, source revision or path, meaningful scenarios, actual commands, pass and failure totals, skips and reasons, untested behavior and remaining blockers. Separate local, browser and remote evidence. For long work give a current estimate based on observed stages. Check delegated diffs and evidence personally. For documentation-only changes validate links, examples and instructions. Never report an unexecuted scenario as successful.
