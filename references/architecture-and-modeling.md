# Owl architecture and modeling

## Follow a command from its boundary to its commit

Trace one complete operation at a time. Identify who authorizes the action, decides eligibility, changes state, emits events, stores the result and commits. Keep each responsibility in one place.

| Location | Responsibility |
| --- | --- |
| `src/Host` | Composition root, typed configuration, module and endpoint discovery, ClientApp startup, shared exception mapping and consolidated migrations |
| `src/<Module>/Presentation/Http/<Feature>` | Feature-level `IHttpEndpoints` group and HTTP `Models` for requests and responses. Put HTTP options in `Http/Configurations/Options`. |
| `src/<Module>/Core/Contract/<Feature>` | Public messages under `Commands` and `Queries`, contract `Models` and service interfaces under `Services` |
| `src/<Module>/Core/Application/<Feature>` | Handlers in `Commands`, `Queries` or `Events`, implementations in `Services`. Put layer configuration under `Application/Configurations` and integration event consumers in `Application/IntegrationEvents/<Feature>`. |
| `src/<Module>/Core/Domain/<Feature>` | Aggregate roots and entities in `Entities`, local `Enums` and `ValueObjects`. Add `Events`, `Exceptions`, `Models`, `Rules`, `Specifications` and `Services` only when needed. |
| `src/<Module>/Infrastructure/SqlServer/<Feature>` | EF mappings, command repositories and concrete read services. Keep projection types in the feature's `Models`. |
| `framework/Core/Domain/ValueObjects` | One file and definition for each shared typed ID in `Owl.Framework.Core.Domain.ValueObjects` |
| `framework/Core/Domain/Enums` | Enumerations with genuinely shared semantics |
| `framework/Core/Contract/Events` | Integration event contracts and shared event building blocks |

Group by business responsibility, lifecycle and ownership. A source schema named Core does not define a business module. Core in code contains the central layers of each module. Keep feature endpoints, workers and transport models with their owner. The Host wires them together. Use the owning module's contract for cross-module reads and commands. Its EF context stays private.

Enterprise owns organizations and address registration, editing, search and independent address permissions. Geography owns the country, province, county and settlement hierarchy. Preserve local geographic names across UI languages, existing IDs and relationships. Document multilingual priority and missing-name behavior. Warehouse refers to `AddressId` and decides warehouse address eligibility. Keep warehouse claims out of Enterprise registration. Catalog owns packaging and product facts. Sale owns its sales-multiple policy by product ID. Identity owns sign-in, sessions and authorization. Identity and Catalog reuse `OrganizationId`.

Use simple, substitutable interfaces with one owner per rule. Apply KISS, YAGNI, DRY and SOLID by removing forwarding layers and duplicate contracts. Use `Entity<TId>`, `AggregateRoot<TId>`, events, repositories and units of work when identity, invariants, transitions or transaction scope justify them.

### Authorization and input

- Enforce an operation claim on the endpoint before dispatch. Use a consistent protected entry boundary for internal commands that have no HTTP route. Never silently remove an existing guard or leave alternate routes open. A domain rule decides eligibility of the resource. A missing record and a record outside the organization must be indistinguishable. A valid record may have empty history.
- Obtain actor, organization and authorized scope from trusted context. The application can gather membership, role and claim facts. A shared domain policy evaluates matching users, managers, roles, intersecting scopes, missing people and self-review for the inbox, notification and decision paths.
- Normalize ordinary text once at ingress. Trim the edges, preserve internal spaces and use one C# utility for Persian and Arabic digits. Run path normalization before route constraints and query, form and JSON normalization before binding. Middleware orders the work. Preserve keys, passwords, tokens, signatures, access keys and file bytes. Cover mixed digits, duplicate keys, nested JSON and multipart files. Keep normalization out of SQL and avoid repeated conversion in handlers, entities and value objects. Other ingestion paths must supply the same canonical representation.
- Keep ordinary names, titles and descriptions as text. Reuse domain rules for required content and length. Define the limit once and reuse it for HTTP shape constraints, EF mapping and tests. A field name or a length limit alone does not justify a dedicated type.

### Construct a valid aggregate

Use a non-public constructor and a named factory. The factory creates the identity, resolves a parent within the organization and checks reference eligibility and uniqueness. Callers supply inputs and typed dependencies. Avoid constructing aggregates directly from command handlers, EF repositories or tests. Keep the EF materialization path private. Create value objects through their own factories. Requests, events and pure rule instances can be constructed by their owners.

```csharp
// Application. Inject the repository and reference port in the constructor.
var customer = await Customer.CreateAsync(customers, references,
    command.OrganizationId, command.Code, command.LegalName, command.DisplayName,
    command.CustomerType, command.TradeClassId, command.GovernmentId,
    command.BuyerTaxNumber, command.ParentId, command.FirstName, command.LastName,
    command.BirthOn, command.PartyId, command.Notes, cancellationToken);
await customers.InsertAsync(customer, cancellationToken);
await customers.CommitAsync(cancellationToken);
return customer.Id;
```

In `Customer.CreateAsync`, resolve a supplied `ParentId` with both organization and ID. Reject a missing or foreign parent using the same typed error. A reference rule checks an active trade class and chooses the person or legal-organization check from `CustomerType`. Match government ID where applicable. Let a domain port expose the required facts. Its Application adapter calls the owner's contracts. The handler should have no claim lookup, ID generation, parent conditional, party switch or rule invocation. Apply the same principle to grades, trade classes, prices, products and every module.

- For a local invariant implement `IBusinessRule` and run `CheckRule` at the operation. For stored facts use a typed repository with `IAsyncBusinessRule.ValidateAsync(CancellationToken)` and `CheckRuleAsync` before mutation. Respect organization, the current ID, active status and differences between registration and reactivation.
- Keep the constructor small. Group each independent business decision into a named domain rule. For example, `NotificationRule.CreateAsync` checks which events allow configuration, whether a review stage belongs to the selected workflow and which audience requires a team or a claim. A stage code validates only its own syntax. The asynchronous participant rule checks membership and team availability through a narrow port. Pass only the inputs needed by each rule.
- Run cheap checks before external lookups. Complete all rules before assigning state and raising an event. Generate the ID inside the factory and capture the timestamp once for both state and event. Keep guards for missing caller inputs. Avoid redundant checks on a freshly generated ID or clock reading. Report the actual invalid field with `nameof`, including the difference between creator and updater. Test invalid combinations, unchanged state on rejection and the complete event sequence on success.
- Pass only the facts needed by a rule. For a price draft pass owner ID, organization ID, the candidate and the relevant duplicate fact. Avoid passing an aggregate back to a rule just for navigation. Keep one public `AddPriceAsync` path. Verify, append and emit one creation event there. Eliminate a parallel `RegisterPrice` bypass.
- Implement an action through its domain method. A public `ValidateMediaChange` wrapper around one rule adds no behavior. Validate ownership, duplicates and primary-image references before registration or upload. Keep `ApplyMedia` as an internal coordinator for image removal, addition, `ChoosePrimaryImage`, document removal and attachment. Emit events only for actual changes. Use Choose for a real choice. Avoid Select methods and Selection types that merely forward the same values.
- Read projections, including file metadata, belong to the feature's data service. Preserve existing product documents by ID when editing. Keep existing names and file records intact. Avoid reconstructing a read model in the aggregate or querying again for an already loaded relationship. State transitions may inspect their own members and enforce invariants.
- Use one cohesive domain service per concept when there is related policy. For example, `ProductCategoryService.SuggestCode` encapsulates the category limit and next-code policy. Avoid one class for each verb and avoid moving aggregate state changes into an unrelated service. Allocation priority and policies choosing between records are domain service concerns.
- In stock reservation, release and consumption, Application supplies authorized inputs and orders the operations. Stock verifies allocations and adjusts the balance. The repository loads and stores.

### Domain service contracts and discovery

Read [Octopus patterns](octopus-patterns.md) for concrete file paths, DI, lock ordering and examples. Before choosing a pattern, inspect matching code and consumers in the actual Octopus checkout. Start with `src/Catalog/Core/Domain/Products/Services/IBrandService.cs`, `src/Catalog/Core/Application/Brands/Services/BrandService.cs` and `src/Catalog/Core/Application/ServiceCollectionExtension.cs`. Follow the interface, implementation, registration and calling rule together. Adapt the pattern to Owl's installed libraries and actual owner. Check equivalent features in every module.

- Declare the capability's domain service interface in the consuming domain feature under Services. Implement it as an internal class in the owning Application feature's Services when it provides domain facts or coordinates domain policy. Keep pure rules and calculations in Domain. A concrete provider adapter belongs in Infrastructure only when it implements a technical integration.
- Inject the interface into the consumer. Register the interface and implementation together in the owning layer's service extension. Keep application services out of SQL registration. Avoid concrete-only scoped registrations such as `AddScoped<BrandService>()`. Reuse one cohesive contract for related operations. Static pure utilities have no service lifetime.
- Octopus uses `RegisterServicesFromAssembly` in application registration and `IDomainEventHandler<TDomainEvent>` in the owning feature. In Owl use the existing dispatch mechanism. Discover typed handlers from the appropriate module assemblies once at startup. Bind the shared state recorder to the owning module's state-event types and scoped context. Avoid a manual registration for each activation, deactivation and price transition. Keep specialized consumers and cross-module handlers. Exclude unrelated types, open generic handlers and duplicate registrations. Verify exact-once delivery for each intended handler, cancellation, scope, rollback and disabled-module isolation. Avoid scanning every assembly on each dispatch.

```csharp
// Core/Domain/Brands/Services/IBrandService.cs
public interface IBrandService
{
    string? SuggestCode(string? lastCode);
}

// Core/Application/Brands/Services/BrandService.cs
internal sealed class BrandService : IBrandService
{
    public string? SuggestCode(string? lastCode) =>
        NumericCodeSequence.SuggestNext(lastCode, 32);
}

// Core/Application/ServiceCollectionExtensions.cs
services.AddScoped<IBrandService, BrandService>();
services.AddScoped<IProductCategoryService, ProductCategoryService>();
```

In an actual implementation take business limits from their owning type. A query handler injects `IBrandDataService` for the filtered last value and `IBrandService` for the suggestion. A command invokes the aggregate factory to enforce uniqueness regardless of what the UI suggested.

### Repository and unit of work

Use `IRepository<TAggregate, TId, TScope>`. It inherits `IUnitOfWork`. Put the typed interface under Domain Services and add only necessary operations. The EF base `SqlCommandRepositoryBase` derives from `SqlUnitOfWork`. Avoid duplicate write interfaces, aliases such as Add/Remove, repeated Get overloads and empty per-module unit-of-work adapters.

1. Load the aggregate in the owner's scope including only relationships required for the change, or call its factory.
2. Invoke the domain operation, then stage the intended write. Use `InsertAsync` for a new root, `UpdateAsync` for a changed existing root and `DeleteAsync` for a removal. Keep the explicit update even when EF tracks the instance. A domain method changes state. The repository registers the write. The unit of work commits. Never force tracked graphs into a modified state just to implement this contract. See [the Octopus and Owl comparison](octopus-patterns.md).
3. Call `CommitAsync` once on the participating repository after all changes in the shared unit. Skip commits on reads, validation failures and unchanged returns. Make later steps such as file uploads explicit in order.
4. Keep atomicity, retries, EF tracking and concurrency primitives in infrastructure. The outer transaction owns completion. Preserve the shared connection, transaction, organization, necessary isolated tracking and service lifetimes across module writes. Do not choose transactions by command name, assembly or string key. Never expose callback execution through repositories or `IUnitOfWork`. Avoid `change`, `validate` and `afterSave` callbacks.
5. Inject services and loggers through constructors. Avoid `new ...Repository(...)`. Never instantiate a repository or resolve dependencies in a handler or catch block. Exercise success, intermediate failure and repeat calls with in-memory dependencies.

### Reads and code suggestions

Route `GetProductItemsByFilterQueryHandler` to `IProductDataService` in Core/Contract with an EF implementation in the feature's SqlServer project. Read models, search, filters and projections live there. Repositories load aggregates for writes and answer typed domain questions. Use `ExistsAsync` with a translatable predicate, or scoped `GetAllAsync<TResult>` with predicate and projection for a genuine set. Keep `DbContext`, `DbSet`, `IQueryable`, EF and SQL out of Application and Domain.

Each use case owns its query. A typed filter describes its criteria. Filtering, ordering and projection are independent. Never apply `ThenByDescending(projection)` as an implicit tie-breaker. Choose an explicit deterministic key. Prefer mapped navigation and EF methods over manual joins. Keep ordering and selection on the server.

For a warehouse center, inspect `WarehouseCenterDataService.GetLastCodeAsync` and the corresponding suggestion service. For a product, inspect `ProductCodingDataService` and its configured template. Keep the query in the owner. Avoid a global `NumericCodeOrder` expression bag. A fixed-width numeric segment can use ordinal ordering within its own prefix and suffix. A variable-width numeric code needs an explicit significant-digit policy and deterministic tie-breaking. Verify the actual EF translation and bounded result.

Return one scalar using `FirstOrDefaultAsync` or an ordered `LastOrDefaultAsync`. Avoid streaming all codes or transferring entire rows. Keep the shared sequence utility pure. The domain service calculates the next value, minimum width, maximum length and exhaustion behavior. A category may preserve `009` as `010`. A mixed set containing `009`, `12` and `P-10` needs an explicit numeric or template policy. Preserve prefix, suffix, significant zeroes, historical codes, organization boundaries and high precision. Exclude irrelevant formats. Check overflow and collisions. Do not normalize stored columns with `Collate` and chained `Replace` calls or introduce a universal numeric query.

### Coordination, errors and shared conventions

- Use a distributed lock to manage concurrency when existing safeguards leave a race condition such as a lost update, competing allocation or duplicate execution. See [when a command needs a lock](octopus-patterns.md). Acquire required command resource locks in typed Mediator pipeline behaviors through injected Application lockers backed by Redis. Keep lock acquisition out of aggregate factories, repositories and command handlers when the command already identifies the resource. Follow the Octopus naming pattern `stocks:organization_id_{id}:warehouse_id_{id}`. Include all resource dimensions in stable order. Acquire multiple locks in deterministic order with bounded timeouts. Hold ownership through commit or rollback, detect a lost lease and let the owner release once. Nested commands cannot release an outer lock. Centralize cleanup and log release failure without reporting a committed operation as failed. Avoid nested cleanup blocks in every handler and SQL application locks in repositories.
- Raise specific domain exceptions with a stable error identity and only relevant typed parameters. Keep diagnostic templates and parameters separate. Resolve display text in the client through typed resource keys. Use the actual member reference such as `nameof(Brand.Name)` for field names. Published claim codes and routes are independent stable contracts. Host maps errors to safe HTTP responses. Avoid fabricated `validation.Require(false, ...)` and ad hoc endpoint error payloads. Never parse SQL error text, constraint names or EF entry types to invent a business field. Preserve a generic conflict path for races.
- Prefer `is null` and `is not null` except where expression-tree translation requires a supported alternative. Use `StockCardModel.Empty` for repeated empty states. Reuse the shared pagination and SQL client defaults. Name timeout options after the specific credential they govern, including temporary tenant validation at sign-in. Derive module registration names from the owning namespace with `nameof` and keep published URLs stable.

## Name and place each type

Use singular module names, the plural of the exact root for feature folders across layers (`ProductCategory` becomes `ProductCategories`), then a responsibility folder. Put each principal C# type, including exceptions, enums and value objects, in its own same-named file. Use layer project names `Domain`, `Contract`, `Application`, `Http` and `SqlServer`. The assembly identifies the owner. Use kebab-case for client files and PascalCase for components.

| Role | Examples |
| --- | --- |
| Command and direct handler | `SignInWithPasswordCommand.cs`, `SignInWithPasswordCommandHandler.cs`, `RegisterLotCommand.cs`, `RegisterLotCommandHandler.cs` |
| Single and list reads | `GetOrganizationQuery.cs`, `GetOrganizationQueryHandler.cs`, `GetOrganizationsQuery.cs` and `GetOrganizationsQueryHandler.cs` |
| Search and paging | `GetProductItemsByFilterQuery.cs`, `GetProductItemsByFilterQueryHandler.cs` |
| HTTP input | `GetProductRequest`, `CreateProductRequest`, `UpdateProductRequest`, `RemoveProductRequest` |
| HTTP output by shape | `ProductItemResponse`, `ProductSummaryResponse`, `ProductResponse` |
| Batch | `CreateBatchOfProductsCommand`, `CreateBatchOfProductsRequest` with individual `CreateProductRequest` items |
| Domain | `Organization`, `OrganizationId`, `OrganizationCode`, `ProductStatus`, `PriceType` |
| Read model | `Core/Contract/Products/Models/ProductItemModel.cs`. Use Model when it clarifies the role. Omit Dto and DTO suffixes. |
| Domain event | `DispatchWarehouseAllowed`, `PurchaseRequestStatusChanged`, `ProductPriceRevised`. Add a handler only for a required reaction that is not already covered. |

Use business names for entities and user intent for commands. Avoid SQL implementation names. A computed balance, report or owned child rarely warrants a feature. Similar subject matter alone cannot justify consolidation. Examine lifecycle, invariant owner and concurrency. Stock owns its reservations. InvoiceSeries manages independent sequencing across invoices.

Keep each use case in a direct `ICommandHandler` with constructor names such as `IAssetRepository assetRepository`. Avoid handler base classes and repeated Repository or UnitOfWork properties. Search across all modules for implicit `new(...)`, seed paths, tests, non-HTTP entry points, DI registrations and contract consumers. Use named factories for values and IDs. Keep the construction of rules, messages and read models at their owning boundaries. Never offer a synchronous factory that bypasses an asynchronous check. Tests and initialization use public behavior too.

## Decide who creates each object

| Object | Supply it through | Review example |
| --- | --- | --- |
| DbContext | The registered scoped context injected into Infrastructure. If an independent lifetime is necessary, use an injected EF factory or the established DI scope. Preserve enlistment. | Inspect `CatalogDbContext` in `src/Catalog/Infrastructure/SqlServer/ServiceCollectionExtensions.cs`. |
| Repository | A single registration binding the interface to its implementation, then constructor injection. | `BrandRepository` receives its context. `CreateBrandCommandHandler` receives `IBrandRepository`. |
| Domain service | An interface declared near the consuming domain, with the implementation registered once in DI. | `SuggestBrandCodeQueryHandler` receives `IBrandService` and the read contract. |
| Aggregate | Its own named factory for creation. Load an existing instance through the repository and call its operation. | `CustomerCreditLimit.CreateAsync` receives the facts service. Never register mutable aggregates as singleton or scoped services. |
| Value object or typed ID | The type's validating factory. Use `Create(value)` for an existing value, `New()` for a new identity, or a meaningful domain name such as `FromParts`. | Keep the constructor private. Only the owning factory invokes it. |

Check explicit constructors, target-typed `new(...)`, object initializers and factory lambdas. A wrapper, seed, mapper, test or nested transaction cannot bypass this boundary. Never hide service construction in a callback or use a service locator inside a use case. Use an injected test double or a test fixture at the boundary. A factory on a domain object owns its private allocation. Never resolve a mutable domain instance from DI to avoid writing a factory.

## Typed values, errors and nullability

- Carry `OrganizationId`, `ProductId`, `UserId` and other distinct IDs through entities, messages, handlers, stores and internal events. Preserve the existing primitive at route, JSON, JWT and database boundaries. Check default structs, nulls and empty GUIDs where they can enter. Changing the internal representation does not authorize a public format or column change.
- A value object is immutable, valid by construction and equal by value. Choose one for a distinct identity, canonical code, amount with currency, range or comparable concept whose rules travel with it. Repeated trivial string checks belong in a reusable domain rule. Use the project's `IValueObject<TValue>` contract where applicable.
- Keep representation and intrinsic checks together. A code object owns accepted digits, length and canonical representation. A second rule that rechecks its format is redundant. Uniqueness within an organization and whether an assigned code may change depend on external facts or aggregate state. They still require rules.
- A typed ID accepts existing input only through its validating factory. Route parsing, persistence converters and explicit conversions must preserve this invariant. Keep the underlying type used by Owl. Octopus uses a string for `BrandId` while Owl uses a GUID. A struct can still be default-initialized by the runtime. Reject missing identities at the boundary, and never use the default value as an invented identity.
- Model `Price` with decimal precision and currency when needed. Derive zero, negative, rounding and scale rules from the business. A price with identity, status and a validity interval can be an entity with a monetary value object. Organization currency is typed, mandatory and set during registration and configuration. Enterprise exchange rates are shared and have no organization ID.
- Validate a typed input once. The aggregate checks cross-field dates, ownership, duplicate rows, allowed states, limits and effects. The handler supplies needed facts. Avoid computing the rule's boolean result in Application or creating a public Ensure wrapper. Keep guard logic for routing and ordinary missing results distinct from business rejections.
- Document when every nullable field may be absent by record type, operation and stage. Draft numbering can wait for finalization. Require `CreatedAt`, `CreatedBy` and other mandatory registration values throughout model, contract and database. Initialize them through valid construction. Avoid fabricated backfills, `null!`, `MemberNotNull` or changing nullability to silence the compiler. Verify the generated migration against the model. Do not run data repair scripts or hand-edit migrations.
- Give duplicate organization code, unavailable username and reused request distinct exception types. Use parameterless constructors when there is no relevant context. Avoid passing reason tokens such as `request_already_used`. Follow `framework/Core/Domain/Exceptions` and the Octopus pattern, for example `InvalidArgumentToCreateValueObjectException<ProductId, Guid>` and `ValueObjectLengthExceededException<ProductCode>` with typed actual length and limit. Supply a fixed template such as `Customer '{customerId}' was not found` with a separate typed ID argument per placeholder. Avoid dotted reason strings, interpolated base messages and sensitive details. Map problem codes at the [HTTP boundary](http-and-client.md).

### Existing and new GUID identifiers

Compare the public API of `D:/Git/Octopus/framework/Core/Domain/ValueObjects/BrandId.cs` and `IdBase.cs`. Owl preserves value semantics for its readonly record structs. Keep the implementation shared in `framework/Core/Domain/ValueObjects/GuidIdentifier.cs` and import the value object namespace. A single static extension implements `Create`, `New` and nullable parsing for `IGuidIdentifier`. Never copy these methods into every GUID identifier.

```csharp
public readonly record struct UserId : IGuidIdentifier
{
    public required Guid Value { get; init => field = GuidIdentifier.Validate<UserId>(value); }
}
```

Use `UserId.Create(existingId)` for an existing user, `UserId.New()` inside the owning creation flow and `UserId.Parse(text)` at a text boundary. An empty GUID cannot identify a user. Test valid compact and hyphenated input, missing and malformed values, equality and JSON materialization. Avoid embedding GUID format strings or slicing identifiers in use cases. A protocol that genuinely requires a particular representation owns that decision at its adapter. Keep generated database identities and business codes on their own lifecycle. See [the code factory and reassignment rule](catalog-brands.md).

## Business validation belongs to Domain

Application services and handlers obtain facts, coordinate calls and persist accepted changes. They never evaluate a business rule, implement eligibility checks or call `ValidateAsync` on a rule. Put the decision inside the aggregate operation or its domain service. A domain-owned asynchronous rule can ask a typed port for a fact. Keep the application implementation limited to retrieving and translating that fact. Check proposed values before mutating existing state. A missing query result, transport parsing and cancellation have their own handling.

Authenticate and authorize every HTTP action at its endpoint or group. Never repeat the access check in a use case. Keep tenant filters, ownership, permitted data scope and domain decisions such as the prohibition on self-approval intact.

## Enumerations and state

Assign every member of every C# enum an explicit, stable integer, including internal, nested and test enums. Preserve existing numeric values, gaps, flags and underlying types. Never shift a zero-based enum to one-based merely for style. For a new enum, decide whether zero has a business meaning. A missing required value must fail binding.

```csharp
public enum ReceiptPhase
{
    Quantity = 1,
    Valuation = 2,
    Final = 3
}
```

Use the same typed value across domain, event, command, query and HTTP models. Store canonical text such as `supplier_quote` with `SqlEnumConverter<TEnum>`. Keep externally defined identifiers stable. Check nullable fields, column lengths, collations, indexes, keys, defaults, check constraints and ordering. Numeric ordinal order and lexical order can differ. Verify the final EF provider mapping. Changing the CLR enum declaration alone does not change stored data.

When migrating populated numeric or bit columns, generate the migration with EF tooling. Convert each existing value to its canonical code in the migration and reverse the mapping before reverting the column type. Preserve nulls. Check the generated scripts in both directions and verify no pending model changes. Avoid handwritten DDL, runtime schema repair and editing applied migrations.

Every status is a member of its owning enum. Never encode statuses using `const string`, `const int`, static readonly aliases, a boolean flag or the output of `nameof`. An independent yes/no fact may remain a boolean. Represent an activation lifecycle with the appropriate status enum. In particular, a Domain Event carrying a previous or next status must carry that enum. The shared JSON and persistence adapters own external codes.

Use `nameof(Brand.Name)` to refer to a member, `ProductStatus.Active` for a status, and the selected locale's resources for a visible label. A name entered by a user is data. Never embed fixed messages, display labels or error prose in business logic. Preserve stable external identifiers through their explicit contracts and central mappings.

Give every closed choice one semantic enum with PascalCase members. Keep `ProductStatus`, `ProductType`, `PriceType` and `ProductPriceStatus.NeedsReview` in `Catalog/Core/Domain/Products/Enums` unless their meaning and members genuinely span modules. Contract use alone does not make an enum shared. Preserve published and stored representations such as `needs_review` with central JSON configuration and `SqlEnumConverter<TEnum>`. Treat MIME types, configurable identifiers and free text such as an account title as open input.

Use `DocumentType`, `DirectoryType`, `ReviewerType`, `PurchaseOrderType` or `OptionType`. Eliminate Kind, `query.Type`, `selector.Type`, magic-string switches and string constant classes for fixed decisions. Reuse the existing review subject instead of adding a second workflow enum and a one-to-one switch. Keep combined external codes at boundaries. Use `Role` and `RoleId` for Identity. A workflow reviewer role has separate semantics.

Model transitions explicitly with `Activate`, `Deactivate`, `Enable`, `Disable`, `Submit`, `Approve` and `Reject`. Avoid generic `SetActive(bool)`, `ChangeStatus(status)` and `MoveTo(status)` setters. Do not branch on status in a handler to select a business operation. Pass omitted edit fields to domain behavior that distinguishes preservation, explicit clearing and disabling. Let the domain own tree traversal, cascades, limits and calculations. Workflow settings choose the review route. The aggregate controls intrinsic draft, final and executed states.

## Catalog example

- Merchandise needs a brand and primary category. Supplies, raw materials, packaging materials and technical items allow both to be absent. Images are optional for every type. Any supplied ID must be nonempty, eligible and in scope. A nonempty image collection has exactly one primary. Never substitute a dummy required reference.
- Follow the Owl and Octopus Catalog region layout. Group Properties first with name and description together, details, creation information and relationships last before methods. Place each backing field beside its read-only property. Maintain dependent initialization order, mapping and schema when reorganizing. Group related behavior by operation.
- Use `ProductImageInfo` and `ProductCategoryInfo` with private lists and read-only views. Use `FileId`. Keep `IsPrimary` on the relationship and avoid duplicating the primary reference on the parent. Enforce selection in Domain and integrity with EF mappings. Preserve existing relationships through migrations in both directions.
- Create children via `AddChild` on the parent. A parent ID and child collection suffice. Check parent existence, permission to have children, active ancestors, organization and cycles. Avoid storing a Parent object on each child. Do not duplicate a child's organization when it is derived from the owner. For independent records use composite keys and relationships in Fluent mapping where needed to enforce tenant consistency.
- Keep product identifiers and `ProductPrice` under Products. The price is an entity of Product. The root changes it and publishes the event. Keep permissions with their feature. Put product and warehouse code templates in `ProductCodeFormats` and `WarehouseCodeFormats` respectively.
- When a document must preserve facts at issue time, embed `CustomerInfo`, `SellerInfo` or `ProductInfo` under `Customer`, `Seller` or `Product`. Keep reference IDs and searchable fields. Verify that later reference edits leave the document unchanged. Read live data by reference. Reserve Snapshot for technical concepts such as EF ModelSnapshot. Map old physical column names compatibly.

## Mapping, registration and initial data

Keep reusable EF converters in `framework/Infrastructure/SqlServer/Converters`. Keep feature-specific converters under the owning module's `Infrastructure/SqlServer/Converters`. Give each converter its own file. Compare `D:/Git/Octopus/framework/Infrastructure/Mongo/Shared/BsonSerializers` for placement. The provider in Owl is EF Core. A framework project must have no shipment-specific mapping or other feature contract. Delivery owns its mapping, Transport owns its relationships and Host connects them at composition. A read projection may depend on another module's contract. Never expose that module's domain type as a shortcut.

Use `OwlBaseDbContext` at runtime and Host `OwlDatabaseContext` for consolidated migrations. Implement `IEntityTypeConfiguration<T>` in `<Entity>Configuration.cs` with schema, collation, names, types, precision, optionality, keys, owned relationships, converters and integrity constraints. Keep EF attributes such as `[Column]` off domain types. Apply configurations and register each typed-ID converter once through context conventions. Use typed IDs between aggregates. Preserve physical contracts through [EF migrations](database-and-file-migration.md). Business effects belong to domain behavior and event handlers. Keep extraction, reconciliation, sync scripts and operational datasets in the separate `sod-sync` project.

Expose each executable layer's registrations through its root `ServiceCollectionExtensions.cs`. Register typed options in the owning layer. For example `AddCatalogHttpServices()` registers `IHttpEndpoints` groups. Host composes modules and maps `app.MapGroup("/api/v1").MapModuleEndpoints()` once. Verify boundaries with [architecture checks](verification.md).

Keep accounts independent of companies. Identity manages explicit membership rows keyed by `UserId` and `OrganizationId` with a typed Enterprise reference. Company selection and session validation consult active membership. Removal revokes access. Use atomic `AccessClaim` codes, roles containing claims and direct user grants. Persist assignments and role state. Compute effective access for the current organization and applicable scope before deciding visibility.

Initialize reference geography with stable IDs and local names. Initialize tenant data such as roles idempotently within its organization. Preserve existing data. Only provision an initial administrator for an empty installation when explicitly enabled, configured and supplied a protected password. Rerunning must preserve passwords and permissions.

## Events, history and consistency

Every domain state change requires a domain event, including edits that preserve status and changes to owned children. Preserve the ordered facts for event sourcing even with zero application subscribers. Add a handler only for a concrete effect and a cross-module message only for an identified consumer. See [domain and integration events](events.md) for the full Octopus flows and the Owl pricing example.

1. On a successful state change, read `DateTimeOffset.UtcNow` once inside Domain. Use the same value for state, event and history. Keep business-effective dates and access query timestamps separate. Store the result in a local variable before constructing its event.
2. Define a small immutable event under `src/<Module>/Core/Domain/<AggregatePlural>/Events`. Use the past-tense fact as its name. Follow the [Octopus event examples and Owl naming rules](events.md). Only the aggregate records them via `Apply` after success. Use specific verbs such as `InvoiceCreated`, `ProductCreated`, `BrandActivated` or `ProductImageChosen`. Reserve Updated for changing details. Give association changes, approvals and rejections precise names. No event for rejected or identical requests. Avoid an extra event list, application-created events, mapping the event to a table or adding an EventId to a domain event.
3. The unit of work manages `GetEvents` and `ClearEvents`. When another module must react, declare the shared message under `framework/Core/Contract/Events` with an `IntegrationEvent` suffix. Register its consumers under `Core/Application/IntegrationEvents/<Feature>`. For durable delivery, stage the integration message and data atomically. A worker delivers after commit. Persist stable concrete integration type, `EventId` and delivery status. Keep event version fields out of payload and outbox. Store policy revisions as document data. Preserve ID, payload and delivery state on renames. HTTP route versions do not name events. Verify duplicate consumption, rollback and retry.
4. Store each concrete domain event with its owner, organization, sequence, time and actor metadata in the same transaction. Include edits that preserve status. A name, price, association, effective date or child can change independently. Read the recorded facts directly. Keep domain status enums on the events that need them. Avoid universal transition columns, compatibility adapters, event-name switches and placeholder hooks.
5. Use infrastructure history for simple audits. Preserve a specialized domain history only when it informs a decision. An outbox tracks delivery. Event sourcing requires ordered, durable events with enough data for deterministic reconstruction. Verify replay without application subscribers. A mission transition is an ordinary domain event unless a separate readable business history is required.
6. Scope history by organization, owner type and ID in recording order. Authorize access to that record first. Cover creation, no-op repeats, rollback, missing actor, returning to a previous state and stale writers leaving no extra event. Share UI only across equivalent meanings. Version checks belong to a domain rule. Raise a dedicated conflict mapped to HTTP 409. A rowversion assists physical concurrency protection. Evaluate the consequence of each race.
7. Never infer business failures in `PersistAsync` or `SaveChanges` from provider numbers, index names, exception messages, entry states or entity switches. The common persistence boundary may report a technical two-writer conflict. Check ownership, versions and uniqueness before writes.

Consult `docs/architecture.md`, `src/Enterprise/Core`, `src/Catalog/Core/Application/Products/Queries`, `framework/Infrastructure/SqlServer` and [workflow ownership](domain-boundaries-and-workflows.md) in the active checkout. Keep transient progress and review notes out of lasting documentation. Use `docs/changes/` for requested change notes.
