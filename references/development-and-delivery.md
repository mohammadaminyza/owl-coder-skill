# Development and delivery

## Start from the active checkout

Read `Owl.slnx`, `global.json`, `Directory.Build.props`, `Directory.Build.targets` when present, `Directory.Packages.props`, the local tools manifest, ClientApp manifest and lockfile. Derive SDK, language, .NET packages and Node requirements from those files. During upgrades change only implicated dependencies and check compatibility, stability and actual resolved versions in CI and relevant tests.

| Need | First source |
| --- | --- |
| Quick start and service status | `README.md` |
| Host from source, Compose and sign-in | `docs/development/running.md` |
| Ownership and physical model | `docs/architecture.md` and the generated SQL Server migrations |
| Saapp and shared components | `docs/design/README.md` and `src/Host/ClientApp` |
| Fixtures, commands and Playwright | `tests/README.md` |
| Images, deployment and tenant options | `docs/deployment/azure-devops.md`, `pipelines/azure-ci.yml`, `pipelines/azure-deploy.yml` and `pipelines/README.md` |
| Infrastructure tradeoffs | `docs/research/` |

## Configure and run

Use ASP.NET Core's standard base, environment, environment-variable and command-line providers in their established precedence. Bind application sections by options type in the owning `ServiceCollectionExtensions` and validate at registration. Keep framework sections such as ConnectionStrings and Serilog intact.

```csharp
services.AddOptions<ClientAppOptions>()
    .Bind(configuration.GetSection(nameof(ClientAppOptions)));
```

Use standard .NET registration. Update related deployment variables, ignored local settings, examples and tests when renaming a section. Keep URLs, origins, connections and timeouts configurable. Separate the API CORS allowlist from Kestrel listeners.

Keep every customer and environment's actual settings outside Git. Use private development files, User Secrets, environment configuration or a target secret store. Use `<CHANGE_ME>` only in a required secret sample. Never print credentials, raw option dumps, JWTs, connection strings or uploaded content. Limit permissions to the intended operators, runtime and pipeline. Keep the actual server, database name and login in the target's `ConnectionStrings.OwlDb`. See [schema and attachments](database-and-file-migration.md).

For a safe startup check, use loopback URLs, isolated settings, no automatic migration or initialization and disabled external integrations. Verify the actual HTTP response for liveness and the UI route. A live Host alone does not prove authentication, dependency readiness or a deployment. For parallel previews separate the Host and Next.js addresses, disposable data configuration and usable sample identities. Separate hostnames or browser profiles too because cookies are scoped to hosts. Only exercise login with authorized fixtures. Avoid touching unrelated processes.

## Bring behavior forward from another branch

1. Inspect status, staged changes, worktrees and unmerged refs. Resolve current `master` and source refs. Use the merge base and source commits to determine the branch-specific delta. An intermediate ref can help recover intended behavior or understand ownership.
2. When requested, rebase the requested branch in a separate worktree. Preserve current master infrastructure, published migrations and structural decisions. Reapply needed behavior using the current model and UI. Do not revive removed code, hardcoded LocalDB, obsolete routes, scratch files or unrelated shared changes.
3. Review file counts and the final diff relative to master. Account for generated EF files separately. Never stage unrelated user work. Use an isolated checkout for a narrow delivery when hooks would otherwise interfere with local edits. Check what is actually staged and what the commit contains.

## Format and respect hooks

Use `scripts/Format.ps1` when present. First restore from approved internal sources or an offline cache. Scope formatting to changed files and inspect the diff. Omit `-Check` only to write formatting.

```powershell
dotnet restore Owl.slnx
npm --prefix src/Host/ClientApp ci
pwsh -File scripts/Format.ps1 -Check
pwsh -File scripts/Format.ps1 -Scope Backend -Check
pwsh -File scripts/Format.ps1 -Scope Frontend -Check
```

Backend uses solution-level `dotnet format` and `.editorconfig`, including IDE0005 for unused imports and IDE0065 for placement. Frontend uses lockfile-pinned Prettier for source, configuration and browser tests. Distinguish tool failures from style differences.

Preserve installed hooks. `pre-commit` checks staged C# and client formatting, JSON, YAML, XML, conflict markers, whitespace and newly added large files, including the generated migration size policy. `pre-push` verifies release tag and version consistency. Verify the staged version when a local fix has not entered the index. Do not bypass checks.

## Release controls

A normal update uses an ordinary commit and push within scope. Only a requested release uses `git release vX.Y.Z` to align backend and ClientApp versions and create the annotated tag. Use `--no-push` for local preparation. `git release --delete vX.Y.Z` removes a tag according to the installed command's scope. Verify the local target, remote target and intended side effects before deleting or replacing a shared tag. An ordinary push does not authorize creating, moving or deleting a tag. A release may trigger automatic dev delivery. Consult the checkout README and command help first.

## CI and CD

Keep pipelines in the solution's `pipelines` folder with explicit responsibilities, shared templates and scripts. Preserve these independently retryable stages.

| Trigger | Compile | Test | Dockerize | Push |
| --- | --- | --- | --- | --- |
| Ordinary master change | Build .NET and Next.js | Run both unit suites | Skip | Skip |
| Valid version tag with verifiable successful master output at exactly the same commit | Reuse | Reuse the successful result | Build from verified output | Publish the built image |
| Valid version tag without eligible output | Compile the tagged commit | Test that output | Only on success | Only after Dockerize succeeds |
| Missing, malformed or non-release ref | Apply the ordinary trigger policy | Follow compile policy | Never | Never |

- Validate the full version tag, commit, pipeline identity, run result and artifact integrity. A nearby SHA, a branch name, an incomplete run or a stale cache cannot prove success. Fall back to a build and test when reuse is unavailable. Never publish failed or mismatched output. Test retry, conflict and unavailable-artifact behavior. Do not overwrite an unrelated published digest.
- Build without public internet. Use the organization's internal registry, Docker mirrors, tool images, package feeds, verified archives and caches. Keep variable names vendor-neutral, for example `IMAGE_REPOSITORY` and `REGISTRY_MICROSOFT`. Use internal services for .NET SDK, runtime, npm, NuGet, scanner image and data. Test a cold or missing cache path as well as a warm run. Avoid hidden public restore, telemetry or audit downloads.
- CI has no target Secure File, SQL, Redis, workbook, customer data or live integration dependency. Keep test execution independent of migrations. Preserve required quality gates. Move verified outputs between stages instead of a full SDK or test image. Build a runtime-only image. Report artifact bytes, compressed versus local image size, queue time, agent switches, restore, compile, tests, image build and push separately. Aim for one to five minutes including Dockerize. A locally cached run cannot establish Azure elapsed time.
- Verify YAML and templates offline first. For example, run `pwsh -NoProfile -File pipelines/tests/Test-Pipelines.ps1` and the available local expansion checks for branches, tags, environments and retries. Validate Compose with synthetic settings. Do not infer Azure resource authorization from local syntax checks.
- Use the existing CI and CD pools and the exact deployment agent for the instance. Diagnose queued demand, enabled state, agent availability and competing work separately from the operating-system service state. Keep pool and service permissions scoped. Separate registry pull from CI publication. Give the scanner pull access only to needed tools.
- Deploy the same verified digest to the selected dev, stage, prod or named customer instance. Use independent databases, appsettings, environment, agent selection and conflict-free ports. Scope the instance variable group to its Secure File reference, for example `APPSETTINGS_SECURE_FILE`. Only CD needs the target file. Validate it before migration. An unresolved login placeholder is an input failure. Identify the incomplete field without logging its value. Never bypass validation or weaken transport checks.
- Host and EF migration consume the same protected `ConnectionStrings.OwlDb`. Avoid parallel databaseServer, databaseName or separate migration-login variables. Keep changing deployment options such as the published port in the target configuration. Preserve the previous file when rotating a reference, verify pipeline-only permission and group selection, and distinguish configuration changes from an authorized deployment. A retry may use the original run's artifact or resolved variables. Check the actual release, environment and revision before executing.
- Never start a real deployment to validate YAML. Apply migrations only in authorized CD, then verify readiness. Report precisely which remote stages actually ran.

## Finish the change

Keep OpenAPI, saved requests and contract tests aligned. Document ownership changes with reasons. Make setup repeatable. Update shared UI examples at `/components` and the design guide. Keep README as the entry point and include prerequisites, commands and observable outcomes in specialist guides. Personally compare the final diff and tests with the requested behavior. Remove unused abstractions and conditions. If delegation was authorized, split independent work, provide specific findings and independently verify every returned change.
