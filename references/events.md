# Domain and integration events

Use this guide whenever a command creates or changes domain state, including an owned child, association, status or schedule. Read the aggregate and its tests before adding a handler.

## Decide what happened

Every change to domain state must be represented by a domain event, even with zero application subscribers. This includes creation, changed values, owned children, associations and each lifecycle transition. A single operation may produce several events. Record each distinct transition in order, even when they affect the same aggregate or the final status matches the starting status. A detail edit can carry multiple changed fields together when it represents one transition and retains all changed values.

| Mutation in Owl | Domain fact | Expected behavior |
| --- | --- | --- |
| Edit product details | `ProductUpdated` | Record the values needed to reconstruct the edit. A separate change in status, price or media needs its own event. |
| Activate or disable a product | `ProductActivated` or `ProductDisabled` | Include the actor and previous state. A repeated request for the current state is a no-op. |
| Add a price or edit a draft | `ProductPriceCreated` or `ProductPriceRevised` | Record the affected price ID. Draft edits alone cannot announce a new selling price. |
| Submit, approve, request review, return or end a price | The corresponding `ProductPriceSubmitted`, `ProductPriceApproved`, `ProductPriceReviewRequested`, `ProductPriceReturned` or `ProductPriceEnded` | Keep lifecycle facts distinct. Approval and becoming effective may occur at different times. |
| Change the primary image or an association | A specific media or relationship event | Retain unchanged identities. No duplicate generic detail event for a media-only operation. |
| Reject a rule, lose a concurrency race or replay an unchanged command | No new committed event | Test unchanged domain state for rule failure and no externally visible effects on rollback. |

Keep the event under the owning aggregate's `Core/Domain/<Feature>/Events`. Check all synchronous and asynchronous business rules in Domain before mutation. Change state and call `Apply` with the same timestamp. Never infer business events from EF property changes, audit columns or the endpoint name. An aggregate owns changes to its children. Check for direct calls that bypass the root.

## Preserve state for event sourcing

Recording an event and reacting to it are independent decisions. Capture every transition regardless of subscriber count. The stream must retain the aggregate identity, organization, order and immutable facts needed to rebuild state. Persist accepted events atomically with the write, handle competing appends and roll back failed writes. An application handler is optional. Never add an empty handler to make an event appear persisted.

Read the actual write and recovery paths. In Owl, `framework/Core/Domain/Entities/AggregateRoot.cs` queues events in `Apply` and the generic root has a constructor that invokes `On` for supplied history. Trace `framework/Infrastructure/SqlServer/SqlUnitOfWork.cs` through dispatch, save and clearing. `framework/Infrastructure/SqlServer/EventRecorder.cs` records only `IStateEvent` changes whose old and new states differ. That history alone cannot recover a price revision while status stays Draft. An outbox tracks delivery separately.

To verify replay, reconstruct the aggregate from committed facts in order with application subscribers disabled. Compare values, child membership and status with the original result after each transition. Rehydration must produce no fresh events, notifications or database writes. Use recorded values and timestamps. If a payload lacks the new values or no durable append and load path can be traced, report the gap. Never claim replay support from a dispatch test.

## Decide whether anything must react

Ask what required outcome would be missing if the event had no new handler. If there is none, keep the event and its persistence, skip the application handler and verify replay. A command handler still runs the use case. Never generate a matching event handler by convention.

- A draft price edit raises `ProductPriceRevised`. Preserve the revised terms for replay. Without a required reaction, skip the handler, integration message and notification.
- A purchase request transition raises `PurchaseRequestStatusChanged`. Reuse the shared recorder for status history. Avoid a dedicated handler that repeats the same write.
- If a different module must act, name its consumer and required effect before adding an integration contract. The approval notice below illustrates that case.

Decide concurrency separately. An event, handler or outbox does not imply a distributed lock. The following traces illustrate specific reactions. Choose only the parts required by the use case.

## A complete Octopus trace

The paths in this section are relative to `D:/Git/Octopus`. These are excerpts of the actual Checkout to Catalog flow. Follow the types through their registration and receiving handler. Owl uses its own contracts and transaction model.

### 1. Domain event

`src/Checkout/Core/Domain/Orders/Entities/Order.cs` owns the transition. The rule runs before either state or events change.

```csharp
public void Approve()
{
    CheckRule(new OrderStatusMusBePaymentPendingOrPaymentVerifiedRule(Id, Status));

    Status = OrderStatusType.Approved;

    Apply(new OrderApprovedDomainEvent(Id));
}
```

`src/Checkout/Core/Domain/Orders/Events/OrderApprovedDomainEvent.cs` declares a local fact with the order identity.

```csharp
public class OrderApprovedDomainEvent(OrderId id) : DomainEvent
{
    public OrderId Id { get; init; } = id;
}
```

### 2. Domain event handler in the originating module

`src/Checkout/Core/Application/Orders/Events/OrderApprovedDomainEventHandler.cs` implements `IDomainEventHandler<OrderApprovedDomainEvent>`. The handler loads the order, then the online-payment branch constructs the external contract.

```csharp
var @event = new OrderApprovedIntegrationEvent(order.Id, order.Payment.Id,
    order.Shipment.DistributionCenter.Id, order.CartId, order.Customer.UserId, order.CreatedAt);
await messageDispatcher.Raise(@event, cancellationToken);
```

The Octopus handler also invokes a notification sender. In Owl, if Notifications owns delivery, keep that reaction in the receiving module. The source handler maps an already accepted fact. Do not move order validity checks into the handler. Include the facts required for the reaction in the event when the current aggregate is still awaiting persistence.

### 3. Integration event contract

`framework/Core/Contract/Events/OrderApprovedIntegrationEvent.cs` defines the message that leaves Checkout. Its declaration begins as follows.

```csharp
public class OrderApprovedIntegrationEvent(
    OrderId orderId,
    PaymentId paymentId,
    DistributionCenterId dcId,
    CartId cartId,
    UserId userId,
    DateTimeOffset orderCreatedAt)
    : IntegrationEvent("Checkout", null)
```

The contract intentionally carries more information than the local event. It identifies the target distribution center and order. Do not serialize the aggregate, EF navigation properties, credentials or unrelated private data into a message.

### 4. Integration event handler in the receiving module

`src/Catalog/Core/Application/IntegrationEvents/Inventories/OrderApprovedIntegrationEventHandler.cs` implements `IIntegrationEventHandler<OrderApprovedIntegrationEvent>`. Its entry point coordinates work on the receiving inventory.

```csharp
public async Task Handle(OrderApprovedIntegrationEvent notification, CancellationToken cancellationToken)
{
    await inventoryLocker.Lock(notification.DistributionCenterId,
        async ct => await SaleStocks(notification, ct), cancellationToken);
}
```

Follow `SaleStocks` to the receiving module's inventory repository, inventory order history service and unit of work. For Owl, delegate the receiving operation to its command, use a Mediator lock only for an identified race that still needs serialization and let the receiving aggregate enforce the rules. Avoid copying framework-specific locking or error handling from Octopus.

## A second trace through Catalog and Basket

1. `src/Catalog/Core/Domain/Products/Entities/Product.cs` calls `Apply(new ProductImageAddedDomainEvent(Id, url, isDefault, accruedBy))` in `AddImage`. Inspect `Core/Domain/Products/Events/ProductImageAddedDomainEvent.cs` for the event payload.
2. `src/Catalog/Core/Application/Products/Events/ProductImageAddedDomainEventHandler.cs` handles the local event. Only a default image leads to `PublishProductCommand`. A local event can have zero, one or several local handlers. Only a change of interest to another module requires integration.
3. `src/Catalog/Core/Application/Products/Commands/PublishProductCommandHandler.cs` constructs `ProductChangedIntegrationEvent` and calls `messageDispatcher.Raise`. The contract lives in `framework/Core/Contract/Events/ProductChangedIntegrationEvent.cs`.
4. `src/Basket/Core/Application/IntegrationEvents/ShoppingCarts/ProductChangedIntegrationEventHandler.cs` updates the relevant draft carts. `src/Catalog/Core/Application/IntegrationEvents/Inventories/ProductChangedIntegrationEventHandler.cs` is a second subscriber. Each consumer owns its reaction and idempotency.

## Apply the pattern to Owl price notifications

First decide which fact a recipient subscribes to. For a draft-review alert use the submission event. For an approval notice use `ProductPriceApproved`. For a customer-facing price change use an effective-price transition. A future scheduled price must not be announced as effective today.

The following is a design example for an approval notice. The current Owl aggregate and outbox interface are real. The notification contract, handler and consumer names below illustrate an extension. Do not create a delivery subscription or send a notification without a requested business use case.

```csharp
public sealed record ProductPriceApprovedIntegrationEvent(
    Guid EventId, DateTimeOffset OccurredAt, Guid OrganizationId,
    Guid ProductId, Guid ProductPriceId)
    : IntegrationEvent(EventId, OccurredAt, OrganizationId);
```

In Catalog, a local handler under `Core/Application/Products/Events` translates the accepted domain event into that contract. It has no validation, permission lookup or external network call.

```csharp
internal sealed class ProductPriceApprovedHandler(
    IIntegrationEventOutbox<ProductPriceApprovedIntegrationEvent> outbox)
    : IDomainEventHandler<ProductPriceApproved>
{
    public ValueTask Handle(ProductPriceApproved change, CancellationToken cancellationToken)
    {
        cancellationToken.ThrowIfCancellationRequested();
        outbox.Stage(new ProductPriceApprovedIntegrationEvent(
            Guid.NewGuid(), change.OccurredAt, change.OrganizationId.Value,
            change.ProductId.Value, change.ProductPriceId.Value));
        return ValueTask.CompletedTask;
    }
}
```

Generate the integration ID once when staging. Reuse that persisted ID and payload for every delivery attempt. A rolled-back transaction must leave neither a price change nor an outbox message. Keep the domain event free of transport identifiers. If recipients need the price at approval time, include the precise amount, currency, effective interval and authorized scope in the approved snapshot. Reading a mutable price later can report a different value.

In the receiving module, handle the contract under `Core/Application/IntegrationEvents/<Feature>`. A conceptual receiver delegates to its own use case.

```csharp
public Task Handle(ProductPriceApprovedIntegrationEvent message, CancellationToken token) =>
    notifications.RecordPriceApprovalAsync(message.EventId, message.OrganizationId,
        message.ProductId, message.ProductPriceId, message.OccurredAt, token);
```

The receiving domain determines the eligible audience and action. Record the processed ID atomically with the resulting notification. Use an idempotent delivery key for external channels. A redelivery after an acknowledgement failure must not notify twice. Preserve cancellation and allow failed deliveries to be retried.

## Check implementation and evidence

- When a handler is needed, inspect `framework/Core/Application/Events/IDomainEventHandler.cs`, `DomainEventDispatcher`, `SqlUnitOfWork` and `IIntegrationEventOutbox<TEvent>.Stage`. Discover the closed handler through the module's application assembly. Check that the same handler runs exactly once after repeated DI initialization.
- For an existing durable transport, inspect `framework/Core/Contract/Events/WarehouseTransferChanged.cs` and `src/Inventory/Infrastructure/SqlServer/WarehouseTransfers/WarehouseTransferOutboxWorker.cs`. Reuse the actual bus or outbox architecture available in the target module. Octopus's dispatcher interfaces are not automatically part of Owl.
- An event recorder maintains local history. An integration consumer performs another module's operation. Do not add an outbox message merely to record history. Do not send irreversible notifications before commit.
- In a unit test assert the changed values, typed event, actor, organization, time and exact count. Repeat the operation and reject an invalid transition. For an existing local reaction, verify its observable effect. When a durable integration is required, check staging with an in-memory port, replay the same ID twice and expect one effect. Exercise cancellation, staging failure and rollback for that path.
- Follow the [specific Owl examples](use-cases.md) for a draft price, dispatch warehouse membership, quality hold reaction and transfer delivery.
