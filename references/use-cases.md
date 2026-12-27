# Owl use cases by engineering decision

Start with the question you need to answer. Read the matching production files and tests in the current checkout. Paths start at the Owl repository root. Each example demonstrates one decision. Reuse the behavior that applies to the task, without importing unrelated dependencies. Compare the implementation with the required design before copying it.

## Who may approve a purchase request?

Open `src/PurchaseOrder/Presentation/Http/PurchaseRequests/PurchaseRequestEndpoints.cs` and `src/PurchaseOrder/Presentation/Http/Shared/PurchasingEndpointAccess.cs`. The protected group establishes identity. The status endpoint chooses the permission for the requested action. The authenticated session supplies both actor and organization.

```csharp
var claim = status is PurchaseRequestStatus.Approved or PurchaseRequestStatus.Rejected
    ? AccessClaim.PurchaseOrderRequestApprove : AccessClaim.PurchaseOrderRequestWrite;
if (!await access.CanActAsync(session, claim, cancellationToken))
    return TypedResults.Forbid();
await sender.Send(new AdvancePurchaseRequestCommand(session.OrganizationId, session.UserId,
    new PurchaseRequestId(requestId), status), cancellationToken);
```

A writer without approval rights cannot approve through the same URL. Verify that denial prevents dispatch. Once access is granted, trace transition rules in `src/PurchaseOrder/Core/Domain/PurchaseRequests/Entities/PurchaseRequest.cs` and `tests/Unit/PurchaseOrder/PurchaseRequestTests.cs`. Permission to request a transition cannot make an invalid transition legal.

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

## When is a local handler justified?

Read `src/Inventory/Core/Application/Stocks/Events/QualityHoldPlacedEventHandler.cs`. Placing a quality hold changes how much stock is available. A local reaction must apply the held quantity to the correct balance. The handler coordinates loading and delegates the mutation to `balance.Hold(domainEvent.Quantity)`. Check the balance after success and the absence of partial changes on failure. Trace concurrency ownership separately for this use case. Do not copy the lock into other handlers.

## Which part of delivery is actually implemented?

Trace `src/Inventory/Core/Application/WarehouseTransfers/Commands/WarehouseTransferCommandHandler.cs` to `framework/Core/Contract/Events/WarehouseTransferChanged.cs` and `src/Inventory/Infrastructure/SqlServer/WarehouseTransfers/WarehouseTransferOutboxWorker.cs`. The command stages a message with the action's event ID. The worker checks the payload and marks the matching local action log as delivered. That local mark alone cannot establish receipt by another module.

For a real producer and receiver, follow the [Octopus order approval and product image flows](events.md). Identify the originating domain event, local reaction, integration contract and receiving module separately. Verify the receiver's effect and repeated delivery using the same message ID. A staged message and a replayable aggregate stream have different purposes.

## How should a filtered product list be read?

Read `src/Catalog/Core/Application/Products/Queries/GetProductItemsByFilterQueryHandler.cs` and `src/Catalog/Infrastructure/SqlServer/Products/ProductDataService.cs`. The handler passes the typed query to the data service. In `GetByFilterAsync`, product type, status and search narrow the result before the stable ordering and projection.

```csharp
return products.OrderByDescending(product => product.Status == ProductStatus.Active)
    .ThenBy(product => product.Code)
    .ThenBy(product => product.Id)
    .ToPagedDataAsync(ProjectItem(), query.Filter, cancellationToken);
```

Changing a projected field must preserve the order and page boundaries. Verify the organization scope and the count on the same filtered set. For a single scalar see `src/Warehouse/Infrastructure/SqlServer/WarehouseCenters/WarehouseCenterDataService.cs` and `src/Warehouse/Core/Application/WarehouseCenters/Queries/SuggestWarehouseCenterCodeQueryHandler.cs`. The read returns one candidate. The code policy calculates the suggestion. A suggestion makes no reservation.

## How does the UI reach the protected API?

From `src/Host/ClientApp/app/features/catalog/product-price-management.tsx`, follow `src/Host/ClientApp/app/features/catalog/product-prices.ts`. The UI path is `/catalog/prices` and the API base is `/api/v1/catalog/product-prices`. In `src/Catalog/Presentation/Http/Products/ProductPriceEndpoints.cs`, compare permissions on history, coverage and writes. Exercise direct API requests as well as UI controls. A hidden action alone cannot enforce a permission.

## How do model and persistence stay aligned?

Compare `src/Warehouse/Core/Domain/WarehouseCenters/Entities/WarehouseCenter.cs` with `src/Warehouse/Infrastructure/SqlServer/WarehouseCenters/WarehouseCenterConfiguration.cs`. The mapping defines uniqueness for organization and code together. Check same-organization conflicts and independent organizations at the domain boundary. Keep the physical constraint in EF configuration. Follow [migration verification](database-and-file-migration.md) when a mapped change is intentional. A new domain event alone does not justify a new table.
