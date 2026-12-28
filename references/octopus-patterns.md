# Octopus patterns for Owl

Use this guide with [architecture and modeling](architecture-and-modeling.md). Read the cited files in `D:/Git/Octopus` and trace a live caller in Owl before copying a design. Paths beginning with `Catalog/` below are relative to `src/` in Octopus. The examples describe responsibilities. Keep Owl's existing Mediator, EF Core, Redis and HTTP contracts.

## Trace one feature through its owners

| Inspect in Octopus | Apply in Owl |
| --- | --- |
| `Catalog/Presentation/Http/Brands/BrandController.cs` uses authentication for listing and explicit write permissions for mutations. `framework/Core/Domain/Enums/UserRoleType.cs` defines typed permissions. | Put action authorization on the endpoint. Keep organization and record scope on reads and writes. Use Owl's effective `AccessClaim` model. For non-HTTP commands apply the equivalent entry policy before acquiring a lock. |
| `framework/Presentation/Http/ServiceCollectionExtension.cs` calls `AddControllers().AddJsonOptions(...)` with `JsonStringEnumConverter`. `src/Host/Startup.cs` configures HTTP services, exception middleware and controller mapping. | Owl uses Minimal APIs. Register `AddOwlHttpJson()` once. Keep the existing snake_case policy and reject numeric enum input. `OwlDomainExceptionHandler` owns exception responses. Keep request parsing out of middleware. |
| `src/Catalog/Presentation/Http/Products/ProductController.cs` uses `[ApiController]` and bound inputs. `Products/Models/CreateProductRequest.cs` declares typed measurement units. `src/Host/Middlewares/OctopusExceptionHandlerMiddleware.cs` handles exceptions. | Use the matching ASP.NET Core binding mechanism for each transport. In Owl bind a JSON body directly or use `[AsParameters]` on a query record. Call `AddValidation()` in each HTTP module so the generator discovers its types. Inspect the owning DTO and check actual HTTP behavior before adding a filter. |
| `framework/Core/Domain/ValueObjects/ProductId.cs` validates typed input during construction. | Use the actual Owl ID and value object type. Normalize input before storage, keep empty and invalid input distinct and carry typed IDs through the entire command. |
| `Catalog/Core/Application/Brands/Commands/CreateBrandCommandHandler.cs` coordinates creation, insertion and commit. `Catalog/Core/Application/Products/Commands/CreateProductCommandHandler.cs` completes a product through an asynchronous domain builder. | Use a single valid construction path. Prefer `CreateAsync` when rules consult other objects. Use a builder only when a real staged construction process needs one. A synchronous overload must never skip an invariant. |
| `framework/Core/Domain/Entities/AggregateRoot.cs` owns rule checks and applied events. `Catalog/Core/Domain/Products/Rules/ProductIdMustBeNewRule.cs` uses an ID and repository. | Pass a rule the precise values and narrow interfaces it needs. Call `CheckRule` or `CheckRuleAsync` in the owning domain operation. Raise the typed domain error before changing state. A unique index still protects integrity under races. Never parse index names to choose a business exception. |
| `Catalog/Core/Domain/Products/Services/IBrandService.cs` and `ICategoryService.cs` are consumed by Products. `Catalog/Core/Application/Brands/Services/BrandService.cs` and `Categories/Services/CategoryService.cs` supply the facts. | Declare the domain-facing interface near its consumer. Inject an internal implementation through module registration. Keep external message types, `ISender`, EF and transaction handling outside the aggregate. Consolidate related operations in a feature service. Keep pure arithmetic in a utility. |
| `Catalog/Core/Domain/Products/Entities/Product.cs` uses `AddImage`, `SetDefaultImage` and `RemoveImage`. `Catalog/Core/Application/Products/Events/ProductImageAddedDomainEventHandler.cs` reacts to the specific event. | Change owned relationships with explicit verbs and emit events only for real changes. Keep retained document identities, original metadata and primary image invariants. Resolve file reads through a scoped data service. A domain method must not assemble a response or query storage. |
| `Catalog/Core/Application/ServiceCollectionExtension.cs` registers handlers from the module assembly, explicitly adds stock behaviors and binds interfaces to services. | Use module DI once. Discover event handlers by the closed handler contract. Bind the correct owner to each state history recorder. Register each lock behavior once with the expected response type. Verify duplicate module registration, closed generic resolution and nested commands. |
| `Catalog/Core/Application/Brands/Queries/GetBrandsByFilterQueryHandler.cs`, `Catalog/Core/Contract/Brands/Services/IBrandDataService.cs`, `Catalog/Infrastructure/Mongo/Brands/MongoBrandDataService.cs` and `Catalog/Infrastructure/Mongo/Products/MongoProductDataService.cs` expose separate filter, ordering, pagination and projection steps. | Use EF LINQ. Apply organization, authorization and feature filters before sorting and taking a bounded page. Give ties a stable domain key. Project only requested fields. Never use a result selector as the secondary sort. For a suggestion fetch the single relevant candidate and let the feature service apply its sequence policy. |

## When a command needs a lock

Use locks for concurrency control where overlapping operations can race. Identify the shared resource and show the interleaving that causes a lost update, duplicate processing or competing allocation. A business rule can be valid for both callers reading the same old state. Check the actual transaction isolation, concurrency tokens, unique constraints and idempotency guarantees. A transaction alone does not necessarily serialize writers. If the existing protections cover the race, stop. Preserve an existing lock until all competing paths have been checked.

For example, two stock count openings for one warehouse can observe the same availability before either count exists. Coordinate on the warehouse. An edit of an existing count can use its own count ID. Compare the [stock count and batch registration examples](use-cases.md).

## Command locks in the Mediator pipeline

Read `Catalog/Core/Application/Inventories/Commands/ReserveStocksCommandHandler.cs` through the final `ReserveStocksCommandPipelineBehavior` declaration, then `Catalog/Core/Application/Inventories/Services/InventoryLocker.cs` and the application DI method. Repeat with `AddInventoryStockCommandPipelineBehavior` and `ChangeInventoryStockCommandPipelineBehavior`. Octopus acquires `inventories:dc_id_{dcId}` with the distributed provider, a bounded wait and cancellation. The behavior calls `next` inside the protected operation. The locker owns disposal.

For a race requiring serialization in Owl, make a typed `IPipelineBehavior<TCommand, TResult>` the entry point for contention on a command resource. Use an injected locker, such as `IStockOperationLocks`. Keep the Redis provider and key formatting in the Application implementation. A scoped locker that shares transaction state must remain scoped. Respect the installed Mediator delegate signature.

```csharp
internal sealed class RegisterLotCommandPipelineBehavior(IStockOperationLocks locks)
    : IPipelineBehavior<RegisterLotCommand, LotId>
{
    public async ValueTask<LotId> Handle(RegisterLotCommand command,
        MessageHandlerDelegate<RegisterLotCommand, LotId> next, CancellationToken cancellationToken)
    {
        if (command.BatchCode is { } batch)
            await locks.AcquireBatchesAsync(command.OrganizationId, command.SupplierId,
                [(command.ProductId, batch.Value)], cancellationToken);
        return await next(command, cancellationToken);
    }
}
```

1. Check entry authorization before lock acquisition. Run the behavior inside the shared command scope when that scope owns release. Hold the lease through the actual commit or rollback, even if the handler has returned. A nested command participates in its caller's scope. Propagate cancellation, timeout and lease loss. Do not call `next` after a failed acquisition.
2. Derive keys from the command's typed identity. Follow `resource:organization_id_{id}:product_id_{id}` conventions. Use the same supplier, product and normalized batch semantics for direct registration and automatic receipt creation. Deduplicate and sort resource keys. For conflicting count operations, choose the resource that owns the invariant. Two attempts to open a count in the same warehouse compete on the warehouse, even before a count ID exists. A lease cannot establish eligibility.
3. If some keys only become known after a protected read, acquire the known parent key first. Resolve the remaining keys under that protection in the owning application operation. Avoid an unlocked preliminary query or a second copy of a mutable graph. Reuse the outer scope and the same deterministic order for all writers.
4. The handler passes typed facts and dependencies to `Lot.CreateAsync`, inserts once and commits. The domain owns product eligibility within the organization, optional supplier eligibility, valid dates and batch uniqueness. `ILotReferenceService` supplies facts through its application adapter. A missing batch reaches the domain's typed invalid-input path. Existing receipt lots retain their identity.
5. Verify locally with fakes. Check order, cancellation while waiting, denial before work, duplicate registration, inner calls, success and exceptional release. Cover the same batch from two paths, distinct organizations, partial dates and an absent supplier. Avoid live Redis and SQL.

## Organization setup and reference data

Separate the contract of a role from the initial list offered to a new organization. Use `Role`, `RoleId` and typed `AccessClaim` values. A stable role code identifies user-facing data. A permission code is parsed at the input boundary. A workflow reviewer type remains a separate concept.

- Keep starter roles, names and grants in a reviewable, versioned reference catalogue belonging to Identity. Keep secrets and environment-specific overrides outside Git. Reject unknown permissions, invalid or repeated codes, empty translations and invalid grants before persisting a set.
- Let Application coordinate initial organization setup. Use domain factories for valid aggregates and the existing unit of work for persistence. Do not create privileged memberships by selecting an account from its name in an EF migration.
- Keep migration and ordinary startup independent of role provisioning. Replaying setup must preserve edited, deactivated and intentionally removed roles. An update to a catalogue applies to a new organization. Changing an existing organization's grants requires a separate authorized action.
- Verify organization isolation, permissions, configured names, replay and rejection using [behavior tests](verification.md). Keep server-side permission checks on assignment. Inspect the role picker and user creation path before changing initial data.

### Reference catalogues in Owl

| Owner | Read together | Verify |
| --- | --- | --- |
| Identity | `src/Identity/Core/Application/Roles/ReferenceData/InitialRoles.json`, `OrganizationRoleSetup`, `Role.Create`, `IRoleStore` and the organization setup handler | Compare every permission by code, including localizations. An administrator membership is a separate grant. Creating an assignable role does not grant its permissions to the administrator or any operator. Validate the full set before the first write. |
| Warehouse | `WarehouseTypes/ReferenceData/InitialUseCase.json` and `WarehouseClassificationSeed` in the module's SQL Server project | Use the configured seed name during setup. Preserve a classification supplied by the organization. |
| General Ledger | `Currencies/ReferenceData/Currencies.json` and `CurrencyCatalogue` in the module's SQL Server project | Match each supported currency once. Preserve numeric codes as strings, the minor unit count and existing entries. |

Shared `ReferenceData.Read<T>` reads a named assembly resource using the central JSON conventions. The project file must embed it under that logical name. Reject invalid schema and permissions. Exercise the published resource in an offline application check. Version product defaults with the source and rebuild after changes. Keep environment-specific settings, tenant secrets and operational credentials outside this catalogue.

Follow organization creation from the endpoint through the command, the typed role factory and the shared transaction. Check that the existing-organization replay path returns before provisioning, and that failures roll back the whole setup. Keep the initial grant set compatible unless a permission change is authorized explicitly.

## Follow an event across modules

Read [domain and integration events](events.md) for Checkout order approval, Catalog inventory processing, product image changes and Basket updates. Apply the same separation to Owl while retaining its outbox, event history and unit of work.

## Choose the right service before adding a file

Read `Catalog/Core/Domain/Inventories/Services/IProductService.cs` with `Catalog/Core/Application/Shared/Products/Services/ProductService.cs` in Octopus. Compare the interfaces for Brand and Category consumed by Products. Trace the consumer, contract, implementation, registration and caller together. Use these boundaries in Owl.

| Question | Owner |
| --- | --- |
| Can this existing product change price or media? | A method on `Product` checks the applicable rules before changing state. Pass the rule the smallest set of typed facts. |
| Is a referenced product available to a lot in this organization? | A rule invoked by `Lot.CreateAsync` asks a domain-facing service for the fact. An internal application implementation translates the request to the owning module's contract. |
| Which eligible items may be allocated together? | A cohesive domain service for the business concept. Keep the policy deterministic and the dependencies explicit. |
| Which row contains the highest usable code? | The use case's data service applies tenant, format and range filters, explicit ordering and one bounded projection. |
| How do digits normalize or a sequence increment? | A value object or shared pure utility. A feature-specific limit belongs to the feature. Avoid extra interfaces for arithmetic, string length or a single delegate call. |
| How should a template, its bounds and the available product code be combined? | Keep related product coding decisions together. Reuse the existing product service or template behavior. Avoid a second `IProductCodeSequenceService` between a query and a utility. |

Before declaring a new service, search all partials, feature interfaces, domain methods and registrations. A reusable service has a coherent responsibility and a domain-facing interface close to the consumer. Register its internal implementation with that interface. Use the existing feature service for related operations. Keep pure operations close to the value they describe. Never introduce a wrapper solely to make a class name end in `Service`.

### Password as a domain service example

Open `D:/Git/Octopus/src/UserManagement/Core/Domain/Users`. Compare `Entities/User.cs`, `ValueObjects/Password.cs`, `Services/IPasswordDomainService.cs`, `Rules/PasswordComplexityRule.cs` and `Rules/PasswordCompareRule.cs`. Trace `User.ChangePassword` into `SetPassword`. The user owns the transition, specific rules decide admissibility, the service provides hashing and comparison and the value object holds the result. This example illustrates responsibility boundaries. Use the project's established identity provider for security-sensitive implementation.

Apply that split to Owl. The aggregate calls `CheckRule` or `CheckRuleAsync` before mutation. Inject a cohesive domain service by interface. Pass input values and narrow fact providers to the rule. Keep transitions, events and identity creation with the aggregate. Avoid a static application helper that combines reference lookups, business decisions and exception translation.

## Follow the creation boundary

Read `D:/Git/Octopus/framework/Core/Domain/ValueObjects/BrandId.cs` and `IdBase.cs`. The private constructor validates an existing identifier. `Create(value)` accepts an existing ID. `New()` generates an identity. In `src/Catalog/Core/Domain/Brands/Entities/Brand.cs`, `Name` is a string. `SetProps` checks a reusable name-length rule and handles optional description and image data separately. The asynchronous creation path checks a repository-dependent rule.

Follow [the Owl factory and value-object criteria](architecture-and-modeling.md). Check the actual consumer. A database context, repository or domain service comes from DI. An aggregate or value object comes from its own factory or the established materializer. Never substitute a direct constructor call, target-typed allocation or a service locator. Read the [event naming comparison](events.md) before adapting an Octopus event.

## Register repositories once

Octopus `Catalog/Infrastructure/Mongo/ServiceCollectionExtension.cs` binds a repository contract directly to its implementation. `Catalog/Core/Application/Inventories/Commands/ReserveStocksCommandHandler.cs` illustrates an isolated scope and a separate locking behavior. Owl uses EF and must additionally preserve the owning transaction.

```csharp
services.AddScoped<IInvoiceRepository, InvoiceRepository>();
```

Keep a single source of repository resolution in DI. Do not repeat context, contract and implementation in a second registration, build repositories with `new`, or inject repository factories into business handlers. Keep transaction enlistment in the shared infrastructure. If nested writes need fresh tracking, use the registered repository in an isolated scope. Preserve organization, transaction ownership, lock lifetime and event dispatch across the boundary. Only the owner can commit or roll back the database transaction. A nested save cannot become an independent commit. Exercise a nested failure as well as the successful path.

## Why an explicit repository update matters

In `D:/Git/Octopus/src/Catalog/Core/Application/Brands/Commands/UpdateBrandCommandHandler.cs`, the use case changes the brand, registers the replacement and commits.

```csharp
brand.Update(request.Name, request.ImageUrl, request.Description, request.UserId);

await brandRepository.Update(brand);
await unitOfWork.Commit();
```

Follow `src/Catalog/Infrastructure/Mongo/Brands/MongoBrandRepository.cs` into `framework/Infrastructure/Mongo/Shared/MongoRepositoryBase.cs` in Octopus. The repository queues a `ReplaceOne` operation and stages pending domain events for its outbox. Changing only the object in memory would omit those operations.

In Owl, `src/Catalog/Infrastructure/SqlServer/Brands/BrandRepository.cs` loads with `AsTracking()`. The domain call in `src/Catalog/Core/Application/Brands/Commands/UpdateBrandCommandHandler.cs` mutates that instance. The following repository call expresses the write intent. `framework/Infrastructure/SqlServer/SqlCommandRepositoryBase.cs` calls `Entities.Update` only for a detached entity. `framework/Infrastructure/SqlServer/SqlUnitOfWork.cs` dispatches events and saves changes. Preserve this separation when switching providers. Never branch on the provider or inspect EF tracking inside the handler.

Verify the command with an in-memory repository that records writes. On a successful edit it receives the changed aggregate once before commit. A missing aggregate or a domain rejection must produce no staged write or commit. Creation uses insert alone. Keep the contract independent of EF and avoid introducing a second save or an extra commit.

## Language and non-HTTP authorization

Read the configured name from the owning module's seed data. Preserve existing tenant edits on replay. Client locale selection stays in Next.js. Keep organization profile settings independent of the HTTP error contract.

## Application and domain exceptions in Octopus

Inspect `D:/Git/Octopus/src/Catalog/Core/Application/Brands/Commands/UpdateBrandCommandHandler.cs` and `Application/Brands/Services/BrandService.cs`. Both look up a required brand and throw `BrandNotFoundException` from `Core/Contract/Brands/Exceptions` with its typed ID. Octopus derives it from `OctopusException`. In Owl use `OwlException` or its resource-missing specialization and keep the application's lookup separate from domain validation.

```csharp
var brand = await brandRepository.GetAsync(command.OrganizationId, command.BrandId, cancellationToken)
    ?? throw new BrandNotFoundException(command.BrandId);
```

In Octopus, `Core/Domain/Promotions/Rules/StepsMustBeValidRule.cs` throws `StepsNotSetException` or `GiftCountMustBeGreaterOrEqualZeroException(step.GiftCount)` from the promotion's domain exceptions. The application service does not repeat these checks. In Owl, `ProductPriceAmount` rejects a parsed amount with `InvalidProductPriceAmountException`. A malformed wire value goes through `ValidationException` with member names. Expose no parallel list of error codes.

Inspect `D:/Git/Octopus/src/Host/Middlewares/OctopusExceptionHandlerMiddleware.cs` for centralized handling. Owl keeps translation in the client. The exception type determines the stable public key after removing generic arity and the Exception suffix. Server diagnostics keep the template and typed arguments separate. Preserve the documented HTTP status of the endpoint. Review the [client error contract](http-and-client.md) before editing either side.

For a command with no HTTP endpoint, use the existing entry policy. `RecordCustomerCreditDecisionCommand` supplies `AccessClaim.CreditCustomerManage` through `IOrganizationClaimRequest`. `CustomerCreditLimit.CreateAsync` enforces validity of the customer scope, center, currency, payment term and decision sequence through rules and `ICustomerCreditService`. The service supplies the scoped facts. The handler coordinates creation, insertion and commit. Include missing references, non-monetary currency, the first decision and overflow in the behavioral tests.

## Review an entire module

1. Inventory all source files, including setup, registrations, contracts, validators, background handlers, integration events and UI callers. Use the module's actual name, for example `PurchaseOrder`.
2. For each mutation trace the entry policy, typed command, optional lock, aggregate operation, rules, write, emitted events and failure response. Identify every mutation path that can bypass a rule. Check tenant and cancellation propagation.
3. Trace every query to a scoped read projection. Check ordering, pagination, numeric formats, reference lookups and data returned across organization boundaries.
4. Trace the handler graph through DI. Check duplicate service registrations, unused adapters, event subscribers and transaction ownership. Preserve meaningful feature boundaries. Merge accidental one-method delegators and remove their dead registrations.
5. Verify behavior with focused scenarios and a clean build. Distinguish files inventoried, paths actually reviewed and behavior exercised. Choose a [real use case](use-cases.md) for the decision under review.
