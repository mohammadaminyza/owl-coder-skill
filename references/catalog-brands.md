# Catalog Brands, from request to committed change

Use this example for brand management only. For other work, choose the matching [Owl use case](use-cases.md). Follow a buyer adding a brand, assigning its first code, deactivating it and reviewing its status history. The interesting case is two requests trying to allocate the same code in the same organization. Read the files below together. The snippets omit imports and unrelated members.

## Start with observable behavior

A manager creates an active brand. Given an available name and code in the current organization, this request returns 201 and an object containing `id`.

```http
POST /api/v1/catalog/brands
Content-Type: application/json

{"name":" Dairy ","codingCode":"0012"}
```

The persisted name is `Dairy` and the canonical code is `12`. A second brand in the same organization cannot claim `12`, even if the first is inactive. An organization with a different ID owns its own namespace. A brand may also start without a code. Once assigned, the code cannot be replaced. A request that combines a rename, a prohibited reassignment and deactivation must leave every field and the event stream untouched.

| Request under `/api/v1/catalog/brands` | Entry policy | Result |
| --- | --- | --- |
| `GET ?activeOnly=true` | `CatalogBrandRead` or `CatalogProductManage` | Paged directory scoped to the session |
| `GET /next-code` | `CatalogProductManage` | Candidate code. Two callers may receive the same suggestion. |
| `POST` | `CatalogProductManage` | 201 and the new ID |
| `PATCH /{id}` with `{"isActive":false}` | `CatalogProductManage` | 204, or 404 outside the visible set |
| `GET /{id}/history` | `CatalogProductManage` | Activation history scoped by both organization and brand |

## 1. Bind and authorize the request

Open `Presentation/Http/Brands/BrandEndpoints.cs` and `Models/CreateBrandRequest.cs`. The endpoint declares the permission. The request validates shape and converts optional input to a typed command. The handler receives neither an HTTP context nor caller-supplied tenant or actor IDs.

```csharp
group.MapPost("", CreateAsync).WithName("CreateBrand")
    .RequireOrganizationClaim(AccessClaim.CatalogProductManage)
    .Produces<CreatedBrandResponse>(StatusCodes.Status201Created)
    .ProducesValidationProblem().ProducesProblem(StatusCodes.Status403Forbidden).ProducesProblem(StatusCodes.Status409Conflict);
```

`OrganizationSession` supplies the organization and actor. `CreateBrandRequest.ToCommand` turns empty optional input into `null`. `BrandCodingCode` parses supported digit forms once and writes invariant digits. The same value is used for locking, uniqueness and storage. An invalid code fails before any distributed lock is taken. `ReviseBrandRequest` carries only the requested changes. The endpoint takes the target ID from the route and the actor's display name from the authenticated request.

## 2. Protect allocation with a command behavior

The code lock and the history recorder solve independent problems. A status-only change uses the existing history recorder and skips the code lock. A code suggestion is a read and reserves nothing. Reuse the allocation behavior only where competing assignments can violate code uniqueness.

Open `Core/Application/Brands/Services/BrandCodeCommandPipelineBehavior.cs` and `BrandLocker.cs`. `IBrandCodeCommand` identifies only commands that can assign a code. Scope the behavior to this interface so unrelated Catalog operations cannot take this lock.

```csharp
internal sealed class BrandCodeCommandPipelineBehavior<TCommand, TResult>(IBrandLocker locker)
    : IPipelineBehavior<TCommand, TResult> where TCommand : ICommand<TResult>, IBrandCodeCommand
{
    public async ValueTask<TResult> Handle(TCommand command, MessageHandlerDelegate<TCommand, TResult> next,
        CancellationToken cancellationToken)
    {
        if (command.CodingCode is { } code)
            await locker.AcquireCodeAsync(command.OrganizationId, code, cancellationToken);

        return await next(command, cancellationToken);
    }
}
```

`AddCatalogApplicationServices` registers the behavior once and binds `IBrandLocker` to `BrandLocker`. The outer `SqlCommandBehavior` establishes the command scope and transaction before the feature behavior runs. The locker builds `brands:organization_id_{organizationId.Value}:coding_code_{code.Value}`. It waits up to three seconds for the configured distributed provider. A timeout raises `BrandCodeAllocationConflictException` before the handler executes. Cancellation propagates.

1. Request A asks for `0012` and acquires the key for `12`. Request B asks for `12` in the same organization and waits on that key.
2. A evaluates the rules, stages the brand and commits. The outer behavior checks for lock loss before completing its transaction. Its scope releases the handle after commit or rollback.
3. B either times out or enters after A finishes. It checks availability again. After A commits, B rejects the duplicate. After A rolls back, B can claim the free code.
4. A status-only change and a code suggestion never reserve a code. Repeated acquisitions of the same key inside one command share the existing handle.

Keep lock lifetime outside the repository and aggregate. The availability rule still matters. The lock serializes competing writers and the rule decides whether this particular change is legal.

## 3. Keep the command handler short

`Core/Application/Brands/Commands/CreateBrandCommandHandler.cs` coordinates construction and persistence.

```csharp
internal sealed class CreateBrandCommandHandler(IBrandRepository brandRepository)
    : ICommandHandler<CreateBrandCommand, BrandId>
{
    public async ValueTask<BrandId> Handle(CreateBrandCommand command, CancellationToken cancellationToken)
    {
        var brand = await Brand.CreateAsync(brandRepository, command.OrganizationId, command.Name, command.CodingCode, cancellationToken);
        await brandRepository.InsertAsync(brand, cancellationToken);
        await brandRepository.CommitAsync(cancellationToken);
        return brand.Id;
    }
}
```

For `ReviseBrandCommandHandler`, load by organization and ID, return the missing result when appropriate, call `brand.UpdateAsync`, stage the update and commit once. Let the endpoint map the result to HTTP. Repository construction, claim queries, code parsing, permission checks and rule evaluation have separate owners.

## 4. Build valid state and enforce a rule

In `Core/Domain/Brands/Entities/Brand.cs` the constructor is private. A caller cannot create a partially valid brand. The aggregate creates the identity, constructs the value object, checks the rules and raises the event.

```csharp
public static async Task<Brand> CreateAsync(IBrandRepository brands, OrganizationId organizationId,
    string name, BrandCodingCode? codingCode, CancellationToken cancellationToken)
{
    CheckRule(new BrandDetailsMustBeValidRule(organizationId));
    var id = new BrandId(Guid.NewGuid());
    var brandName = new BrandName(organizationId, name);
    await CheckRuleAsync(new BrandNameMustBeAvailableRule(brands, organizationId, id, brandName.Value), cancellationToken);
    if (codingCode is not null)
        await CheckRuleAsync(new BrandCodingCodeMustBeAvailableRule(brands, organizationId, id, codingCode.Value), cancellationToken);

    var brand = new Brand
    {
        Id = id,
        OrganizationId = organizationId,
        Name = brandName.Value,
        CodingCode = codingCode?.Value
    };
    brand.Apply(new BrandCreated(DateTimeOffset.UtcNow, organizationId, id));
    return brand;
}
```

`Core/Domain/Brands/Rules/BrandCodingCodeMustBeAvailableRule.cs` asks one question with a bounded existence query. Supply exactly the inputs the rule uses. Excluding the current ID lets the same rule work during creation and first assignment.

```csharp
internal sealed class BrandCodingCodeMustBeAvailableRule(IBrandRepository brands, OrganizationId organizationId,
    BrandId id, string value) : IAsyncBusinessRule
{
    public async ValueTask ValidateAsync(CancellationToken cancellationToken)
    {
        if (await brands.ExistsAsync(brand => brand.OrganizationId == organizationId &&
            brand.Id != id && brand.CodingCode == value, cancellationToken))
            throw new BrandCodeAlreadyInUseException(organizationId, value);
    }
}
```

`Brand.UpdateAsync` computes candidate values first. It checks whether code assignment is still allowed and validates changed values before writing any field. A successful detail change raises `BrandUpdated`. A state change calls `Activate` or `Deactivate`. Calling either method when the requested state already holds is a no-op. An exception must leave the aggregate in its previous state with no new events.

## 5. Separate domain events, history and external delivery

`BrandCreated` and `BrandUpdated` express detail changes. Status history is driven by `BrandActivated` and `BrandDeactivated`. Renaming and deactivating an active brand in one update raises `BrandUpdated` followed by `BrandDeactivated`. The current `BrandUpdated` carries IDs and time but lacks the new name. This illustrates event emission and status history. Full event sourcing also requires the missing values and a durable replay path. This is the actual activation event from `Core/Domain/Brands/Events`.

```csharp
public sealed record BrandActivated(DateTimeOffset OccurredAt, OrganizationId OrganizationId,
    BrandId BrandId, UserId Actor, string? ActorName) : IStateEvent<Brand>
{
    string IStateEvent.AggregateId => BrandId.Value.ToString("D");
    UserId? IStateEvent.Actor => Actor;
    string IStateEvent.PreviousState => "Inactive";
    string IStateEvent.NewState => "Active";
}
```

Trace `AddStateEventHistory<CatalogDbContext>` in the module registration. `SqlUnitOfWork` dispatches pending events, saves the changes and clears dispatched events. The outer transaction covers the aggregate and recorded history. Register the recorder convention once. Avoid repeating a handler registration per event. A rejected operation cannot produce committed history.

`Infrastructure/SqlServer/Brands/BrandConfiguration.cs` maps organization-scoped name uniqueness, row version and activation concurrency. Code availability is checked by the domain under the allocation lock. Do not assume a unique code index exists. Keep EF exceptions technical and never parse constraint names to identify a business rule.

Brand activation does not publish an external message. When another module genuinely needs delivery, follow `src/Inventory/Core/Application/WarehouseTransfers/Commands/WarehouseTransferCommandHandler.cs`. Stage `WarehouseTransferChanged` through `IIntegrationEventOutbox<WarehouseTransferChanged>` in the same write transaction. Dispatch after commit and deduplicate retries with the stable event ID. See [domain boundaries and workflows](domain-boundaries-and-workflows.md).

For the four event roles and a product price notification example see [domain and integration events](events.md).

## 6. Query only what the screen needs

`Core/Application/Brands/Queries/SuggestBrandCodeQueryHandler.cs` asks the read side for one candidate and delegates the next-code policy to the feature service.

```csharp
internal sealed class SuggestBrandCodeQueryHandler(IBrandDataService data, IBrandService brandService)
    : IQueryHandler<SuggestBrandCodeQuery, string?>
{
    public async ValueTask<string?> Handle(SuggestBrandCodeQuery query, CancellationToken cancellationToken)
    {
        var lastCode = await data.GetByFilterAsync(query, cancellationToken);
        return brandService.SuggestCode(lastCode);
    }
}
```

`Infrastructure/SqlServer/Brands/BrandDataService.cs` keeps the sequence query separate from the paged directory. This ordering is correct for the normalized, unsigned decimal representation guaranteed by `BrandCodingCode`. A legacy store containing mixed text or padded codes would require its own compatibility decision before adopting this ordering.

```csharp
public Task<string?> GetByFilterAsync(SuggestBrandCodeQuery query, CancellationToken cancellationToken) =>
    Query<Brand>().Where(brand => brand.OrganizationId == query.OrganizationId && brand.CodingCode != null)
        .OrderByDescending(brand => brand.CodingCode!.Length)
        .ThenByDescending(brand => brand.CodingCode)
        .Select(brand => brand.CodingCode)
        .FirstOrDefaultAsync(cancellationToken);
```

The length puts `10` above `9`. The second term orders equal-length digit strings. Project only the code and take one row. `NumericCodeSequence` handles the arithmetic and width limit in memory. Do not bring every code to the client or run digit replacement functions in SQL. The ordering belongs to this query. A different projection must never implicitly change the sort.

- For the directory, apply the organization, search and active filters first. Sort by the requested domain key, then name and ID. Project `BrandItemModel` as a bounded page.
- For history, `GetBrandStatusHistoryQueryHandler` checks scoped existence through `IBrandDataService` before calling `IEventHistory<Brand, ActivationState>`. An unknown or foreign ID yields a missing result without exposing another organization's events.
- For a name lookup, `GetOrganizationBrandNameQueryHandler` uses the read service. Keep `IBrandRepository` for command-side aggregate operations and the facts needed by their rules.
- Follow the Next.js page at `src/Host/ClientApp/app/(workspace)/catalog/brands/page.tsx` to `app/features/catalog/directory-actions.ts`. The server action uses the authenticated session, sends the narrow request and revalidates the directory on success. A conflict should preserve the user's input.

## 7. Prove the behavior

Open `tests/Unit/Catalog/BrandTests.cs`. The in-memory repository supplies facts to the real aggregate. The important assertion is that a failed combined change has no partial effect.

```csharp
[Fact]
public async Task RejectedReassignmentDoesNotRenameOrDeactivateTheBrand()
{
    var brand = await Brand.CreateAsync(new StoredBrands(), Organization, "Dairy", null, CancellationToken.None);
    var brands = new StoredBrands(brand);
    await brand.UpdateAsync(brands, null, new BrandCodingCode(Organization, "01"), null, Creator, null, CancellationToken.None);
    brand.ClearEvents();

    await Assert.ThrowsAsync<InvalidBrandException>(() => brand.UpdateAsync(brands, "Other",
        new BrandCodingCode(Organization, "2"), false, Creator, null, CancellationToken.None));

    Assert.Equal("Dairy", brand.Name);
    Assert.Equal("1", brand.CodingCode);
    Assert.True(brand.IsActive);
    Assert.Empty(brand.GetEvents());
}
```

Use `[Theory]` for normalization, invalid values and boundary cases. Use `[Fact]` for sequences of state changes. Exercise the actual production handler and behavior with controlled dependencies when checking the complete path.

| Scenario | Evidence to require |
| --- | --- |
| Blank name, malformed code or more than 32 digits | Rejection before a write. Include non-ASCII digit forms in the accepted cases. |
| New code, duplicate code, same code in a different organization | One canonical value per organization. An inactive brand still owns its code. |
| First assignment, attempted reassignment, status-only edit | The first succeeds, the second has no partial effect, and the last needs no code lock. |
| Lock denied, cancelled or lost | No successful transaction. Release acquired handles on every exit. |
| Rename and deactivate an active brand in one update | Expect `BrandUpdated` then `BrandDeactivated` even without an application subscriber. |
| Deactivate twice, then reactivate | Exactly one deactivation and one activation, with the original actor and organization. |
| Foreign organization asks for history | No foreign events or existence disclosure. |
| Last code `9`, `10` or a maximum-width run of nines | Correct numeric order, then exhaustion without wraparound. |
| Endpoint policy or DI changes | Check allowed and denied paths, read interfaces, single behavior registration, order through commit and scope disposal with isolated dependencies. |

From the Owl root, after restoring from the approved offline sources, run the focused suite.

```powershell
dotnet test tests/Unit/Catalog/Catalog.Unit.Tests.csproj --no-restore -c Release --filter FullyQualifiedName`BrandTests
```

The focused suite covers the aggregate. Follow [verification](verification.md) for wider command, contract and architecture checks. A passing unit test alone cannot establish network connectivity, database concurrency or a running Redis service.
