# ERP boundaries and workflows

## Decide who owns a change

Trace the use case, lifecycle, writer, transactional invariants and consumers. Give a concrete failure that a different boundary would cause. For example, a second model for an existing shop can retain an obsolete location after the owning shop moves. Prefer the current owner's published contract. Record the former owner, destination, historical references and effective permissions before moving responsibility. A menu title, table count or repeated folder name is insufficient evidence.

| Area | Ownership and constraints |
| --- | --- |
| Organization and sales | Enterprise owns organizations and headquarters structure. A general team belongs to an organization. Sales roles, team membership and routes follow sales use cases. Keep the repository's `Sale` name and avoid a parallel network model. Refer to Customers for the account when it is the current owner. `Customers/Customers` alone cannot justify a split or merger. |
| People and work | Use Enterprise for shared people and commercial parties. WorkTime or its established equivalent owns leave, attendance, missions and work review. Employment owns employment data and contracts. A reward belongs to Payroll when it shares the payroll calculation and payout lifecycle. Determine salary-order meaning and component units. A percentage requires a base, precision, application time and valid range. |
| Purchasing | An internal requisition and a supplier order can be two roots in one process. Separate contexts only when ownership, control or commercial obligations differ. |
| Production | Apply the same test to BOMs, manufacturing routes and revisions. Avoid a parallel `ProductionCatalog` when production already governs them. Product type, materials, packaging and supplies can share Catalog while sale, purchase, production and storage rules differ. |
| Locations | Headquarters, `SalesCenter`, `WarehouseCenter` and a warehouse each use typed IDs and organization scope. Do not restore retired branch or `DistributionCenter` concepts. Distinguish sales coverage, warehouse coverage, sales routes and distribution routes. |
| Logistics | Warehouse owns physical centers, locations, sections and layout. Inventory owns balances, reservation, transfer and recorded movements. Fulfillment owns picking, completion, shortage and load planning and confirmation. Follow the actual Transport or Delivery owner for trips and shipping. |
| Market research | Resolve shops, areas, people and geometry through the owning contract. Avoid duplicate `MarketShop` or `MarketTerritory` identities. Page titles may differ from aggregate names. |

## Decision flows and worklists

1. Distinguish intrinsic domain status, the organization's versioned definition, running instance, current stage, permitted action and recorded decision. Model manager-to-HR and similar sequences as configured transitions. The aggregate governs intrinsic state and does not hardcode a chain of roles.
2. Store the reviewer type and its parameter at each node. Resolve the direct manager from the applicant's current reporting relationship. A worklist role, group or named user applies only when selected for that organization. Different reviewers or conditions can route the same approval or rejection to different destinations.
3. Give matching conditions a defined priority and a fallback. Reject a missing required path, forbidden cycle or destination outside the definition. Allow paths to merge where valid. Check authorization at the API for effective role, organization, module and record scope. Bound Super User to explicitly assigned modules and organizations. Test that it cannot cross those boundaries.
4. Let the domain policy evaluate actor identity, claim intersections, missing actors, managers, scoped roles and self-review consistently across worklist, notification and decision. Keep Identity roles separate from workflow reviewer roles. Keep the base policy effective before disclosing stage-specific information.
5. A running case retains its starting revision. Apply changes to subsequent requests. Persist the decision stage, actor, time, outcome and revision. Deliver integration events via outbox. Avoid creating a table for every event. Report the actual decision history.
6. A process settings page edits the same definition in the [shared decision tree](interactive-components.md). Keep sample routes for technical exploration only. Use the owner's API for loading and saving. Backend logic remains authoritative.

### Publishing and using a workflow

- `ProcessFlow` owns the organization, process identity, revision and definition. Check the expected revision and tenant before mutation. Preserve the original graph and event sequence on a conflict. Only successful publication changes the active definition. A receipt draft has its own revision, editing step and base published revision. Never use a dummy graph wrapping a second graph.
- `WorkflowGraph` describes a route used by several modules. It has no independent identity. Keep topology checks separate from process eligibility. `WorkflowTopology` checks reachability, unknown targets, cycles and duplicate fallbacks. `IProcessFlowDomainService` owns publication policy and simulation. Pick behavior from a typed process, without an `extended` boolean. The supplier policy belongs to PurchaseOrder.
- Use `WarehouseReceiptSource.Custom`, `ReceiptPhase.Valuation`, `WorkflowAction.SaveValuation` and `WorkflowDecision.Approve`. Avoid a helper that only compares a string to a literal. Model receipt identity and draft/publication state independently. Only contract and storage adapters encode identifiers. Keep administrator-defined stage codes and configurable labels as data.
- Carry `WorkflowReviewer` through steps, worklists, grants and decisions. Use `ForUser` and `ForClaim`. Compare typed identities, claims and roles. Never split prefixes, build role/user/claim strings or perform a string round trip to decide access. A direct manager is resolved from the relevant relationship. Only the persistence boundary handles pre-existing encoded keys.
- Test merging branches, loops, priority, missing destinations, absent fallbacks, ineligible reviewers, tenant isolation, stale drafts, publication and simulation. Verify that a running instance continues to use its saved revision.

## Operational invariants

- Warehouse checks only affected locations before deletion. Fulfillment coordinates picking and dispatch. Inventory owns traceable receipt and issue lines. A lot may have several balances. Resolve or create the lot in the same receipt transaction.
- Compute `Available = OnHand - Reserved - Held` before as well as after persistence. Sale eligibility also depends on lot status, expiration and a valid price in the sales context. Use explicit receipt and issue operations with their detail lines.
- For moves, counts and adjustments, use repeatable request identities and simulate competing writers. If concurrent changes could still over-allocate stock, protect only the contested stock keys with short transaction-scoped Redis locks in deterministic order. Include the lot only when a separate lot invariant requires serialization. Cover collisions and retries with in-memory coordination. No live multi-connection database is required.
- Record `CreatedAt` and `CreatedBy` at creation and `UpdatedAt` and `UpdatedBy` at edit. Track final posting actor and time separately only when distinct from drafting.
- A ProductPrice retains its workflow status. It is effective when Approved and inside its validity window with an exclusive end. Avoid a separate Inactive status. Units per pallet belong to `ProductPackaging`. A template segment's presence flag and type are distinct.
- Name editable suggestions with `Suggest` and read them only when needed. The owning registration transaction allocates the final number and enforces uniqueness. A suggestion is never a reservation.
