---
name: owl-development
description: Develop, review, test and deliver Owl ERP and Saapp ClientApp changes. Use for Owl checkouts and worktrees, including domain modeling, application and HTTP boundaries, EF Core migrations, shared UI, offline verification and Azure Pipelines.
---

# Owl Coder

Use this skill in an Owl checkout or worktree. Confirm `Owl.slnx` and `src/Host` at the repository root. Read the active checkout's instructions, project layout, architecture tests and tool versions. Resolve paths from that checkout. Use `D:/Git/owl-skill-coder` as the canonical skill source on the maintainer's machine.

## Mandatory checks for every agent

For a workflow, trace the definition, draft, published revision, running instance and actual reviewer separately. Read [the workflow ownership example](references/domain-boundaries-and-workflows.md) and [the Password domain service pattern](references/octopus-patterns.md). For shared infrastructure, verify which module owns the mapping and read [the converter and enum rules](references/architecture-and-modeling.md).

Read this section first. Choose the nearest [real Owl use case](references/use-cases.md) for each decision, then follow the relevant reference rows. A single example cannot establish the design for every feature. For each changed use case, identify the actual files that own its entry, state change, rules, event and read side. Review the diff against this table before returning a result.

| Question | Required evidence |
| --- | --- |
| Who authenticates and authorizes HTTP access? | The endpoint or route group enforces both before dispatch. Trusted session supplies identity. Test anonymous, forbidden, permitted and out-of-scope requests. |
| Which endpoint fits the business operation? | Read [the HTTP examples](references/http-and-client.md) from Basket, Category and Product. Use PUT for details and a named PATCH for each small transition. Omit the body when route IDs and the session suffice. Take a focused request only for required inputs. |
| Who decides whether a change is legal? | Domain rules invoked by the owning factory or operation. Application services, command handlers and event handlers perform no business validation. Domain determines eligibility from typed facts. |
| Who creates dependencies and domain objects? | Inject the DbContext, repository and domain service through DI. Call only the owning factories for aggregates and value objects, including IDs. Reject direct and target-typed construction at call sites, even in examples, seeds and tests. |
| Does this need a value object? | Keep ordinary names and descriptions as text. Introduce a value object for identity or a distinct concept with intrinsic validity or behavior. Validate it once inside its private construction path. A domain rule covers relationships, state or external facts. |
| How is a status represented? | Use the owning enum in decisions and events. Explicitly assign every C# member its stable numeric value. Persist canonical text through the shared EF converter. Keep serialization attributes off models. Never use `const` fields, boolean surrogates or `nameof` as status values. Use `nameof` for member references. Resolve visible text from localized resources. |
| Where does an event live? | Use a concise past-tense name such as `BrandCreated` in the aggregate's Domain Events folder. A published contract belongs in Contract Events and ends in `IntegrationEvent`. Keep storage formatting out of domain events. |
| Who binds and validates HTTP input? | Use typed request members and the single HTTP JSON policy. Register ASP.NET Core validation in the project declaring the models. Bind query records with `[AsParameters]`. Prove malformed input stops before dispatch. Keep business rules in Domain. See [HTTP binding](references/http-and-client.md). |
| Which events cover the state changes? | The aggregate must raise a domain event for every state change, including changes to details, owned children and associations even when status stays the same. Account for every transition in order. A rejected or unchanged operation emits none. |
| Where do changes come from? | Trace the owning module's domain events into Event Sourcing and back to the authorized history query. Use [Catalog product and category changes](references/use-cases.md) for the concrete paths and their current limits. |
| How does history work? | Record each real change once per affected stream even without a subscriber. Use `IEventHistory<TAggregate>` for the entire stream or `IEventHistory<TAggregate, TEvent>` for a concrete event. Never guess a status from an event name. |
| What happens to a superseded path? | Remove the old contract, adapter, fallback, callers and fixtures together. Keep one supported path. Generate schema changes with EF and disclose destructive operations before applying them. |
| Can event sourcing rebuild the state? | Persist the ordered facts independently of application subscribers. Verify replay from the committed events, including when no event handler is registered. Flag missing payloads or stream persistence explicitly. |
| Does the event need a handler? | Default to none. Name the required reaction and its owner. Reuse existing recorders or consumers. Add an integration event only for an actual cross-module need. |
| Does the operation need a lock? | Use locks to control concurrency and prevent race conditions. Identify the conflicting operations and shared resource. Use a scoped Mediator lock only when existing concurrency controls leave the race unresolved. |
| Who owns coordination? | Application invokes use cases. DI supplies repositories once. The outer transaction owns commit, rollback and release of any acquired locks. |
| How does a change reach storage? | After changing an existing aggregate, call its repository's `UpdateAsync` before the owning commit, including when EF tracks it. The use case must also work with a repository that has no change tracker. |
| Who owns a read? | A read service scopes, filters, orders and projects the bounded result. A query never loads a write repository to enforce existence. |
| How is behavior demonstrated? | Put varying inputs above a `[Theory]` with typed data when appropriate. Use `[Fact]` for one fixed case. Preserve and assert the event sequence, including on rejection. |
| What establishes completion? | Name the actual checks, failed scenarios fixed and any remaining risk. Preserve user edits and the authorized delivery scope. |

If a requirement conflicts with older sample code, apply the rules above and explain the relevant difference. Read the actual implementation before reusing a snippet. Never claim a review solely because a guide was opened.

## Work through one behavior

1. Describe what the user does and what changes. Identify the owner of the data and rule, active organization, applicable scope, expected event and visible outcome. Check the existing contract and permitted reference data. When a convention is disputed, inspect a current Owl example and the actual relevant implementation in `D:/Git/Octopus` if available. A table name or a page layout alone cannot define a module.
2. Trace the route, permission, request, handler, aggregate operation, persistence, read path and UI. Reuse the owning module, shared components, typed IDs and contracts. Give each concept one authoritative model. For a branch port, compare with current `master` first and carry over only the requested behavior. Respect removals, ownership changes and infrastructure improvements.
3. Authenticate and authorize at the HTTP endpoint or route group. Let `Create` or `CreateAsync` establish valid state. Keep business decisions and state changes in Domain, coordination in Application, HTTP in Presentation and storage and read projections in Infrastructure. Model first, then generate migrations and the snapshot with EF.
4. Verify the successful path, a meaningful failure or regression and relevant architectural boundaries. Check the actual published route and user-visible result. Report the tested revision, commands, evidence, skipped checks and limits. For multi-part work, distinguish verified, active and blocked items and give an evidence-based estimate where possible.
5. Keep unrelated edits and unmerged work intact. Respect the requested boundaries for local changes, staging, commits, pushes, releases and deployments. Treat a temporary operational choice as specific to that run.

## Read the relevant references

| Task | Guide |
| --- | --- |
| Create or change domain state, handle a domain event, publish an integration contract or consume one | [Events with two Octopus traces](references/events.md) |
| Trace Octopus services, Mediator lock behaviors, event registration, reads and organization setup | [Octopus patterns](references/octopus-patterns.md) |
| Choose factories, value objects, enums, DI, rules, repositories and EF mappings | [Architecture and modeling](references/architecture-and-modeling.md) |
| Decide ERP ownership, scope, inventory, pricing and workflow behavior | [Domain boundaries and workflows](references/domain-boundaries-and-workflows.md) |
| Implement versioned APIs, identity and Saapp pages | [HTTP and client](references/http-and-client.md) |
| Build shared selectors, forms, calendars, grids, maps, drawings and decision trees | [Interactive components](references/interactive-components.md) |
| Change schema or transfer attachments | [Database and file migration](references/database-and-file-migration.md) |
| Run locally, format, integrate branches and deliver through CI/CD | [Development and delivery](references/development-and-delivery.md) |
| Design scenarios, choose a test level and substantiate results | [Verification](references/verification.md) |
| Pick the right example for authorization, a command, an async rule, a race, an event, a query, a client flow or EF | [Real Owl use cases](references/use-cases.md) |
| Work specifically on brand details, code assignment or activation history | [Catalog Brands](references/catalog-brands.md) |
