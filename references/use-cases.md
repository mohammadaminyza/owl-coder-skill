# Owl use cases by engineering decision

Start with the question you need to answer. Read the matching production files and tests in the current checkout. Paths start at the Owl repository root. Each example demonstrates one decision. Reuse the behavior that applies to the task, without importing unrelated dependencies. Compare the implementation with the required design before copying it.

## Who may approve a purchase request?

Open `src/PurchaseOrder/Presentation/Http/PurchaseRequests/PurchaseRequestEndpoints.cs` and `src/PurchaseOrder/Presentation/Http/Shared/PurchasingEndpointAccess.cs`. The protected group establishes identity. The status endpoint chooses the permission for the requested action. The authenticated session supplies both actor and organization.

```csharp
var claim = status is PurchaseRequestStatus.Approved or PurchaseRequestStatus.Rejected
    ? AccessClaim.PurchaseOrderRequestApprove : AccessClaim.PurchaseOrderRequestWrite;
if (!await access.CanActAsync(session, claim, cancellationToken))
    return TypedResults.Forbid();
```

The snippet ends before dispatch. A writer without approval rights cannot approve through the same URL. When binding the existing request identity, use the type’s validating factory. Treat a direct ID constructor in existing code as a migration point. Verify that denial prevents dispatch. Once access is granted, trace transition rules in `src/PurchaseOrder/Core/Domain/PurchaseRequests/Entities/PurchaseRequest.cs` and `tests/Unit/PurchaseOrder/PurchaseRequestTests.cs`. Permission to request a transition cannot make an invalid transition legal.

## Where are credit decisions validated?

Read `src/Credit/Core/Application/CustomerCreditLimits/Commands/RecordCustomerCreditDecisionCommandHandler.cs`. The use case calls the factory and persists the accepted result.

```csharp
var decision = await CustomerCreditLimit.CreateAsync(command.OrganizationId, command.Scope, command.Terms,
    customerCreditService, cancellationToken);

await customerCreditLimitRepository.InsertAsync(decision, cancellationToken);
await customerCreditLimitRepository.CommitAsync(cancellationToken);
return decision.Id;
```

Under `src/Credit/Core/Domain/CustomerCreditLimits`, follow `Entities/CustomerCreditLimit.cs`, `Rules/CustomerCreditReferencesMustBeValidRule.cs` and `Services/ICustomerCreditService.cs`. The rule decides whether the scope, sales center, currency and optional payment term are valid. `src/Credit/Core/Application/CustomerCreditLimits/Services/CustomerCreditService.cs` supplies facts through the interface. Use a missing payment term and an inactive currency as separate rejection cases. An absent optional term requires no lookup.

## How can two operations race when registering a lot?

Under `src/Inventory/Core/Application/Lots`, read `Services/RegisterLotCommandPipelineBehavior.cs` and `Commands/RegisterLotCommandHandler.cs`. Two writers can both check availability before either inserts. The behavior coordinates the conflicting work before the factory checks the current state.

```csharp
if (command.BatchCode is { } batch)
    await locks.AcquireBatchesAsync(command.OrganizationId, command.SupplierId,
        [(command.ProductId, batch.Value)], cancellationToken);
return await next(command, cancellationToken);
```

Check the acquisition path in `src/Inventory/Core/Application/Stocks/Services/StockOperationLocks.cs`. Check the exact duplicate condition in `src/Inventory/Core/Domain/Lots/Rules/LotBatchMustBeUniqueRule.cs`. The domain compares both dates as well as organization, product, supplier and batch. The lock key and the business rule have different jobs. Compare direct registration with receipt entry and keep the lock through the owning transaction.

Use `tests/Unit/Inventory/InventoryLotTests.cs` for duplicate and reference cases. Test concurrency separately with controlled competing calls. A duplicate rejection in a sequential test alone cannot establish the lock order or lifetime.

## What is the shared resource before a stock count exists?

Read `src/Inventory/Core/Application/StockCounts/Services/OpenStockCountCommandPipelineBehavior.cs`. Two attempts to open a count for the same warehouse would have different new count IDs. Both must coordinate on the existing organization and warehouse.

```csharp
await locks.AcquireCountOpeningAsync(command.OrganizationId, command.WarehouseId, cancellationToken);
return await next(command, cancellationToken);
```

Compare `src/Inventory/Core/Application/StockCounts/Services/StockCountCommandPipelineBehavior.cs` for a command targeting an existing count. Simulate contention on one warehouse and independent progress on another. A query showing stock counts has no reason to acquire an opening lock.

## Which changes to a product price need events?

Open `src/Catalog/Core/Domain/Products/Entities/Product.cs` at `RevisePriceAsync` and `src/Catalog/Core/Domain/Products/Entities/ProductPrice.cs` at `ReviseAsync`. A draft can change amount while its status stays Draft. The owning product still raises the revision event.

```csharp
var previousStatus = price.Status;
var at = await price.ReviseAsync(prices, terms, cancellationToken, revisedAt);
if (at is { } changedAt)
    Apply(new ProductPriceRevised(changedAt, OrganizationId, id, Id, previousStatus, actor, actorName));
```

Read `OnlyAChangedDraftRaisesAPriceRevision` in `tests/Unit/Catalog/ProductPriceTests.cs`. Follow revision, submission and approval as distinct state changes with separate events. A repeated save without a change emits none. The current `src/Catalog/Core/Domain/Products/Events/ProductPriceRevised.cs` demonstrates emission. Its metadata alone cannot reconstruct the revised terms. Apply the [replay checks](events.md) before treating a stream as complete.

## Does a change to a child collection count?

Read `src/Warehouse/Core/Domain/WarehouseCenters/Entities/WarehouseCenter.cs` at `AllowDispatchFrom`. Adding an association or enabling a disabled one changes the allowed dispatch warehouses. Both paths raise `DispatchWarehouseAllowed`. An already enabled association returns without another event. The center itself can stay active throughout. Test membership and event count together. See `tests/Unit/Warehouse/WarehouseCenterTests.cs`.

## When does a field deserve a value object?

Compare `D:/Git/Octopus/src/Catalog/Core/Domain/Brands/Entities/Brand.cs` with `D:/Git/Octopus/framework/Core/Domain/ValueObjects/BrandId.cs`. Plain name text uses a length rule. An ID has identity semantics and a validating factory. A numeric business code has a canonical form. The code's intrinsic format is validated in the value object. Availability in an organization belongs to an async domain rule. See the [worked example](catalog-brands.md).

## How are Product and ProductCategory changes recorded and read?

Both aggregates belong to Catalog. For a request to show changes, trace the actual event from its owner to storage and the authorized read. For a request to rebuild the aggregate, also check the complete event payload and replay order.

| Catalog operation | Event emitted by the aggregate | Current history coverage |
| --- | --- | --- |
| Disable a product | `ProductDisabled` | The typed status recorder captures the transition to Inactive. |
| Deactivate a category branch | `ProductCategoryDeactivated` | Each previously active category records its own transition, including affected descendants. |
| Edit product details | `ProductUpdated` | The event carries identifiers, time and actor. It omits the edited values. |
| Rename a category | `ProductCategoryUpdated` | The event omits the new name. The status timeline cannot reconstruct the rename. |

**Write path.** Read `src/Catalog/Core/Domain/Products/Entities/Product.cs` and `src/Catalog/Core/Domain/ProductCategories/Entities/ProductCategory.cs`. Compare the event records in their respective `Events` folders. In `ProductCategory.Deactivate`, the changed category owns each event.

```csharp
category.Status = ProductCategoryStatus.Inactive;
category.UpdatedAt = at;
category.Apply(new ProductCategoryDeactivated(at, OrganizationId, category.Id, actor, actorName));
```

**Current storage.** Catalog registers `AddEventHistory<CatalogDbContext>(typeof(Product).Assembly, typeof(ProductPrice))`. Follow `SqlUnitOfWork`, `IEventStore`, `EventDbContext<TContext>` and `CatalogDbContext.Append`. Record the concrete organization event and its payload in the unit of work before dispatch. The Catalog context also records a price event against its price ID. A revision belongs to both streams. A rename belongs to its owner even when no status changes. A recorder must actually append events. Never introduce an empty virtual hook.

Use exactly two history contracts. `IEventHistory<Product>` returns every recorded event for that product. `IEventHistory<Product, ProductPriceRevised>` filters that product's history by the concrete domain event before materialization. Never pass a status enum as the second generic argument. When adding a module, verify its recording context, organization scope, mappings, registration, migration and tests for detail changes, same-status revisions and rejected writes.

**Read path.** Check access at the endpoint and scoped existence in the query. `framework/Infrastructure/SqlServer/SqlEventHistory.cs` filters `StoredDomainEvent<TContext>` by organization, aggregate type and ID. The handler returns the matching records in descending sequence order. `framework/Presentation/Http/EventHistoryResponse.cs` exposes only the event identity, type, time and actor. Keep internal payloads private. Translate event labels in the client. Never guess state from a name or deserialize a partial payload in the query handler.

| Protected GET route | Query handler | Typed history |
| --- | --- | --- |
| `/api/v1/catalog/products/{id}/history` | `src/Catalog/Core/Application/Products/Queries/GetProductHistoryQueryHandler.cs` | `IEventHistory<Product>` |
| `/api/v1/catalog/product-categories/{id}/history` | `src/Catalog/Core/Application/ProductCategories/Queries/GetProductCategoryHistoryQueryHandler.cs` | `IEventHistory<ProductCategory>` |

**Verify the distinction.** Start with `tests/Unit/Catalog/CatalogIntegrityTests.cs`. Deactivate a branch with an active child and an already inactive child. Expect an event for each category that changed and none for the inactive child. Check isolation across organizations and aggregate types. Then try a rename followed by deactivation. To claim full [event sourcing](events.md), demonstrate that replay restores both the new name and the inactive status without reading today's entity. An HTTP history summary alone does not establish replay.

## When is a local handler justified?

Read `src/Inventory/Core/Application/Stocks/Events/QualityHoldPlacedEventHandler.cs`. Placing a quality hold changes how much stock is available. A local reaction must apply the held quantity to the correct balance. The handler coordinates loading and delegates the mutation to `balance.Hold(domainEvent.Quantity)`. Check the balance after success and the absence of partial changes on failure. Trace concurrency ownership separately for this use case. Do not copy the lock into other handlers.

## Which part of delivery is actually implemented?

Trace `src/Inventory/Core/Application/WarehouseTransfers/Commands/WarehouseTransferCommandHandler.cs` to `framework/Core/Contract/Events/WarehouseTransferChanged.cs` and `src/Inventory/Infrastructure/SqlServer/WarehouseTransfers/WarehouseTransferOutboxWorker.cs`. The command stages a message with the action's event ID. The existing `WarehouseTransferChanged` name predates the `IntegrationEvent` suffix convention. Preserve the existing serialized identity until a compatible migration is available. The worker checks the payload and marks the matching local action log as delivered. That local mark alone cannot establish receipt by another module.

For a real producer and receiver, follow the [Octopus order approval and product image flows](events.md). Identify the originating domain event, local reaction, integration contract and receiving module separately. Verify the receiver's effect and repeated delivery using the same message ID. A staged message and a replayable aggregate stream have different purposes.

## Which asset owns this transaction?

Trace `ApproveAssetTransactionCommandHandler`, `IAssetRepository.GetTransactionAsync`, `Asset.ApproveTransaction` and `AssetTransaction.Approve`. Fetch the asset and its requested transaction together under organization, asset and transaction identifiers. Return the feature's typed missing-resource exception for a missing scoped result. Keep cross-aggregate ownership and allowed transitions in Domain. Verify the actual approval event and the additional status event when the transaction changes the lifecycle. A failed approval must leave both objects unchanged.

Use an injected directory for external facts about currency, location, cost center and accounts. An asynchronous domain rule decides whether the proposed entry is valid. Retrieve a single projected model through the feature data service for a read. Keep the query handler independent of the write repository. Never route these operations through a static `RequireAssetAsync` or `RequireTransactionAsync` helper.

## How should a filtered product list be read?

Read `src/Catalog/Core/Application/Products/Queries/GetProductItemsByFilterQueryHandler.cs` and `src/Catalog/Infrastructure/SqlServer/Products/ProductDataService.cs`. The handler passes the typed query to the data service. In `GetByFilterAsync`, product type, status and search narrow the result before the stable ordering and projection.

```csharp
return products.OrderByDescending(product => product.Status == ProductStatus.Active)
    .ThenBy(product => product.Code)
    .ThenBy(product => product.Id)
    .ToPagedDataAsync(ProjectItem(), query, cancellationToken);
```

Changing a projected field must preserve the order and page boundaries. Verify the organization scope and the count on the same filtered set. For a single scalar see `src/Warehouse/Infrastructure/SqlServer/WarehouseCenters/WarehouseCenterDataService.cs` and `src/Warehouse/Core/Application/WarehouseCenters/Queries/SuggestWarehouseCenterCodeQueryHandler.cs`. The read returns one candidate. The code policy calculates the suggestion. A suggestion makes no reservation.

## How does the UI reach the protected API?

From `src/Host/ClientApp/app/features/catalog/product-price-management.tsx`, follow `src/Host/ClientApp/app/features/catalog/product-prices.ts`. The UI path is `/catalog/prices` and the API base is `/api/v1/catalog/product-prices`. In `src/Catalog/Presentation/Http/Products/ProductPriceEndpoints.cs`, compare permissions on history, coverage and writes. Exercise direct API requests as well as UI controls. A hidden action alone cannot enforce a permission.

## How do model and persistence stay aligned?

Compare `src/Warehouse/Core/Domain/WarehouseCenters/Entities/WarehouseCenter.cs` with `src/Warehouse/Infrastructure/SqlServer/WarehouseCenters/WarehouseCenterConfiguration.cs`. The mapping defines uniqueness for organization and code together. Check same-organization conflicts and independent organizations at the domain boundary. Keep the physical constraint in EF configuration. Follow [migration verification](database-and-file-migration.md) when a mapped change is intentional. A new domain event alone does not justify a new table.
