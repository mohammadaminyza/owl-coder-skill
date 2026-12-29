# HTTP contracts, identity and the Saapp client

## Choose the route from the operation

Start with the business verb, the affected resource and the input the caller must supply. Separate a change to editable details from a small state transition. Read the following real controllers under `D:/Git/Octopus/src` before designing an Owl endpoint. Examples below show paths relative to each controller. Keep Owl's `/api/v1` prefix, tenant scope and endpoint claims.

| Intent | Octopus example | Request and dispatch |
| --- | --- | --- |
| Read a bounded list | `Catalog/Presentation/Http/Products/ProductController.cs` and `Brands/BrandController.cs` | `GET /page/{page_number}?page_size=10&search=tea`. Bind the page from the route, filters from the query and pass a paged query to the mediator. |
| Read a tree | `Catalog/Presentation/Http/Categories/CategoryController.cs` | A collection GET returns the category tree. Use a tree query when the client needs a connected hierarchy. |
| Create | Category and Product controllers | `POST` the create request to the collection. Dispatch the feature's create command. On success these endpoints return 201 and the new ID. |
| Edit details | Category, Brand and Product controllers | `PUT /{id}` with an update request containing the editable fields. Keep transitions out of the update body. |
| Change status | `CategoryController` and `ProductController` | `PATCH /{id}/active` and `PATCH /{id}/disable`. The route and authenticated context supply everything. Each operation has its own command. |
| Select an existing relationship | `ProductController` and `ProductImageController` | `PATCH /{product-id}/categories/{category-id}/set` and `PATCH /{product-id}/images/{image-id}/default`. Both IDs are in the route. Authorize access and let the owner enforce the relationship. |
| Change a nested entity | `Catalog/Presentation/Http/Products/ProductCombinationController.cs` | `PUT /{product-id}/combinations/{combination-id}` takes editable fields. Append `/active` or `/disable` to that resource for a bodyless PATCH. |
| Increment or decrement one item | `Basket/Presentation/Http/ShoppingCarts/ShoppingCartController.cs` | `PATCH /{cart-id}/items/{item-id}/increment` or `/decrement`. The operation defines the quantity change. Do not ask for the current or desired quantity. |
| Add a cart line | Same shopping cart controller | `POST /items` uses an input model with the combination, quantity, sales price and optional promotion. Keep the item identity and business facts distinct from the signed-in user. |
| Remove a resource | Shopping cart and product image controllers | `DELETE /{cart-id}/items/{item-id}`, `DELETE /{cart-id}` or `DELETE /{product-id}/images/{image-id}`. Disabling a record preserves it and has its own transition. |
| A transition needs user input | `Delivery/Presentation/Http/Shipments/ShipmentController.cs` | `PATCH /{shipment-id}/confirm` needs no body. `/assign` accepts `AssignDistributorRequest`, `/cancel` accepts `CancelShipmentRequest` and `/start` accepts `GeoLocationRequest`. Keep only the inputs for that operation. |

For a small transition, use an explicit action on the resource. If identifiers and the session determine the change, send no body. Avoid an empty object, an `isActive` flag, a generic status setter, a string action switch and a toggle that reverses itself on retry. If the transition needs a reason, quantity, location or decision, give it a narrow typed request. Field count alone cannot decide the HTTP method. Never place private input in a URL. Take identity from the trusted session even when the command also needs route IDs.

### Follow the command past the endpoint

1. Check authentication and the exact permission before dispatch. Bind route IDs using their factories. Send one typed command. Preserve tenant and resource scope. Do not add alternate routes just because Octopus has more than one route.
2. Inspect `Catalog/Core/Application/Categories/Commands/DisableCategoryCommandHandler.cs`. It loads the category, throws the typed missing-resource exception if necessary, calls the domain operation and stages the update before committing. `Catalog/Core/Application/Products/Commands/SetProductCategoryCommandHandler.cs` delegates category selection to the product.
3. Inspect `Basket/Core/Application/ShoppingCarts/Commands/IncrementCartItemQuantityCommandHandler.cs`. The handler calls the cart operation with its domain dependencies. Its pipeline serializes the conflicting writes through the cart locker. A small HTTP request can require substantial domain work. Check actual race conditions before introducing any lock.
4. Raise the owning event on every effective change, even with no subscriber. Repeated activation must preserve state and emit no duplicate event. Increment is different. Replaying an increment can change quantity twice. Check the existing retry and idempotency contract.
5. Verify the response against the controller method. Octopus Brand and Category updates return an empty 200. Product edits and cart increments return 204. An Owl caller expecting no payload must not parse empty JSON. Exercise the first page, filters, invalid bounds, success, missing target, denied access and repeated transition. Update the server action, proxy, OpenAPI and client tests together whenever the path changes.

For the implemented Owl flow, inspect [Catalog Brands](catalog-brands.md). Treat other Octopus examples as design guidance. Check each Owl endpoint before documenting it as available.

## Register routes and JSON once

The Host owns `/api/v1`. In each module's `ServiceCollectionExtensions`, pass its own namespace name to `AddHttpModule`, for example `nameof(Owl.Fulfillment)`. The framework derives kebab-case. Verify multiword names against the public route and module activation. Map relative feature routes with static `Map`. Avoid a per-endpoint `public string Module =>` property. Keep ClientApp, OpenAPI, Location, documentation, saved requests and Postman on the same versioned path, such as `POST /api/v1/identity/sign-in`.

Keep compatible changes on the current version. For a breaking change identify the migration path for existing consumers and the new group, for example `/api/v2`. Health and OpenAPI documents have their own deployment paths.

Use domain enums for all statuses and closed choices, including two-state lifecycles. Never introduce a parallel list of string or integer constants. The member reference `nameof(Brand.Name)` identifies a field. It cannot express a domain status. Keep user input as data. Resolve labels, validation messages and display text in Next.js through the selected client locale and translation resources. See `src/Host/ClientApp/app/i18n/messages.ts` and `src/Host/ClientApp/app/i18n/purchase-messages.ts`. The Host maps typed errors to public contracts. Avoid hard-coded display text and preserve external keys at their single owning boundary.

Octopus configures controller JSON through `AddControllers().AddJsonOptions(...)`. The exception middleware handles failures. In Owl register `AddOwlHttpJson()` once on the Host. It uses `ConfigureHttpJsonOptions` with the existing `OwlJson.Enums` policy. The following shows the policy for reference. Do not register a second converter.

```csharp
services.ConfigureHttpJsonOptions(options =>
    options.SerializerOptions.Converters.Add(
        new JsonStringEnumConverter(JsonNamingPolicy.SnakeCaseLower, allowIntegerValues: false)));
```

Use the shared converter when it already exists. No body-rewriting middleware is needed for enum binding. All supported enums automatically use snake_case strings for requests and responses. Reject numbers, numeric strings and unknown names. Never decorate individual enums or properties with `JsonConverter` or `JsonStringEnumMemberName`. Avoid custom per-type converters for compound workflow identifiers. A combined workflow code is a boundary representation of a typed domain key. Parse it in the request mapper and expose its canonical value in the response. Carry typed values internally. Preserve existing persisted JSON and test both directions, including reviewer and condition field names. Keep permission-only fields internal and expose a dedicated HTTP response. Keep all JSON attributes off domain, contract and HTTP models. This includes `JsonIgnore`, `JsonPropertyName`, `JsonConverter` and `JsonStringEnumMemberName`. Use shared JSON options and typed transport records. When a published field name must remain stable, configure its mapping once in the owning boundary using `nameof`. Verify existing payloads, missing fields, null behavior, round trips and unknown enum input. A computed domain decision belongs in an operation. Never serialize it accidentally.

## Automatic request validation

Use `services.AddValidation()` in the Host and in each HTTP project that declares endpoint request models. The .NET validation generator discovers types in the assembly containing the registration. A Host-only registration can silently miss a module. Verify this with a request that binds successfully but fails a constraint in that module.

```csharp
public sealed record PublishWarehouseTransferPolicyRequest(
    [property: Range(1, int.MaxValue)] int ExpectedRevision, bool Enabled,
    long? ApprovalQuantity, bool AllowPartialReceipt)
{
    public required WarehouseTransferRoute Route { get; init; }
    public required WarehouseTransferApproval Approval { get; init; }
}
```

- JSON requires explicit presence for mandatory enums. Use `required` even when zero is a valid member. Make genuinely optional values nullable. Pass the bound values to the command. Avoid string switches, per-field parsing, parallel enum lists and manual formatting in response models.
- Use data annotations for simple transport constraints. For related fields use `IValidatableObject` on the request, as in `CreateProductionPlanRequest`. Return member paths with `nameof`. ASP.NET invokes validation before dispatch. Never call `request.Validate()` or `ThrowIfInvalid()` inside an endpoint. For embedded JSON in a multipart field, the shared reader deserializes with the same options and validates once because the nested object bypasses HTTP binding.
- JSON options do not bind query strings. Use `QueryEnum<TEnum>` for a snake_case URL parameter and pass its typed value on. Check the public names in OpenAPI. Retain explicit route conventions for path segments.
- Keep permission checks on the endpoint, business decisions in Domain and error translation in the client. Map validation failures centrally to the existing error contract. Avoid exposing framework-generated prose.
- Follow `tests/Integration/Host/HttpRequestValidationTests.cs`. Exercise known wire values, omissions, unknown tokens, numbers, invalid ranges and invalid paging through actual binding with in-memory requests. Assert the endpoint delegate never runs for rejected input. Keep database and external services out of these tests.

## Bind, authorize and respond

1. Put typed transport models in `Presentation/Http/<Feature>/Models`. Use `<Verb><AggregateSingular>Request` and keep word order consistent with [commands and handlers](architecture-and-modeling.md). Bind the request directly. Use `[AsParameters]` for a record of query or route values and explicit binding names where the public URL differs. Constructing the record inside the endpoint skips automatic validation.
2. Use `PagedRequest` and `PagedResponse<T>` over HTTP and `IPaginationFilter` and `PagedData<T>` in queries. Derive a paged query directly from `PaginationFilterBase(PageNumber, PageSize, Search)` and pass the query itself to the data service. Keep projection independent from ordering. For example `GetProductRequest` maps to `GetProductItemsByFilterQuery`, which returns `PagedData<ProductItemModel>` for a `PagedResponse<ProductItemResponse>`. Validate page, sort and direction at the boundary. Count and sort the identical authorized filtered set before paging.
3. Enforce both authentication and authorization before dispatch. In Owl, `HttpEndpoints.MapModuleEndpoints` applies `RequireAuthorization()` to the protected module group. Let the registered authentication scheme establish `OrganizationSession`. The endpoint must enforce its specific action with `RequireOrganizationClaim` or a scoped policy and authorize the exact organization, warehouse, section or other resource involved. A valid session alone cannot grant an action. Check every alternate route, internal command, job and consumer before moving a guard. Preserve a trusted internal boundary for commands without HTTP exposure. Do not expose a new endpoint merely to authorize an internal use case.
4. Avoid `Authorization.StartsWith("Bearer ")`. Never parse a Bearer prefix by hand, authenticate twice, append duplicate headers or fetch the same general claim list in the handler. Reject unauthorized calls before the handler executes. Maintain organization filters in repositories and queries. Keep domain decisions such as self-approval, assignment and a valid state transition in the aggregate. If the resource can change between authorization and execution, carry the authorized resource identity or version into the command and reject a stale change.
5. Validate by actual document type, user organization and operation across lists, details, edits, attachments, downloads and status changes. Match client and API behavior. Exercise the mapped routes in memory with controlled identities. Check anonymous access (401), a disabled module or missing permission (403), an out-of-scope resource (403 or a non-disclosing 404) and the granted path. Assert zero dispatches of the protected operation for every denial and exactly one on success. Verify direct URLs, single rights and combined rights.
6. Use the exception that owns the failure. Keep an unreadable decimal or invalid request shape in transport validation. Let the value object or business rule throw its specific domain exception for a parsed value. Capture JSON member paths for validation. Handle exceptions centrally, keeping status codes and useful structured metadata such as missing price types. Never invent an error enum, duplicate the exception in a message table on the server or publish raw messages, templates, attempted values or private parameters.
7. Propagate `CancellationToken` through authentication, mediator, reads and persistence. Identify genuine disconnection using `RequestAborted`. A canceled request must receive no identity. Distinguish service timeout, internal failure and client abort. Investigate duplicate requests and excess prefetch at their origin.
8. For a resource with an explicit optimistic version, serialize `version` and require `If-Match` for protected edits and deletes. Return 412 for a stale condition, 428 for a required missing condition and 400 for malformed input. The [Catalog Brands](catalog-brands.md) contract uses 409 for conflicts and has no `If-Match` requirement. Keep API versions, entity revisions, event identities and schema migrations independent.

```csharp
group.MapPost("", CreateAsync)
    .WithName("CreateProductCategory")
    .RequireOrganizationClaim(AccessClaim.CatalogProductManage);
```

## Sign-in and organization scope

- The sign-in form asks for username and password. The company is an Organization. After validation use an active `IsPrimary` membership. Each account has at most one primary membership. If none is active, open the first permitted organization. Never grant a session for a removed or inactive membership.
- `JwtUserTokenGenerator` issues a token for one permitted organization. Derive `OrganizationId` from the validated `organization_id` claim using the common extension. Treat the session organization as the data scope. A workspace requires a valid session. Use HttpOnly cookies and Secure in production. Scope caching and file authorization to the owning contract.
- `AccessTokenResult` represents an access token and expiry. A token-pair response contains only the credentials and their expiration information. Fetch current user and active organization from `GET /api/v1/identity/session`. Align samples, client and Postman.
- Offer switching inside the workspace using the same account's effective memberships. On switch update data and invalidate or partition cached state. Preserve an existing selection after a failed form action.
- Check `src/Identity/Presentation/Http/Users/UserEndpoints.cs`, `src/Identity/Core/Application/Users/Commands/SignInCommandHandler.cs` and `src/Host/ClientApp/app/features/identity/sign-in-form.tsx` for the current flow.

## Compose Saapp pages

Use the English brand **Saapp**. Follow `docs/design/README.md`. Load the configured name and logo from Host with the bundled asset as fallback. Use Mantine for controls, Tailwind for layout and the shared fonts, registered icons, typography, palette and tokens.

| Location | Responsibility |
| --- | --- |
| `src/Host/ClientApp/app/features/<feature>` | Page behavior and feature composition |
| `app/ui` | Shared controls and their accessible behavior |
| `app/api` | HTTP headers, timeout, cancellation and error handling |
| `app/i18n` | Typed nested locale resources |
| `/components` in development | Working examples using the same public component API as real pages |

Inspect the matching example before adding controls. Reuse shared workspace headers, buttons, fields, Dialog, Toast, DataGrid, static tables, status displays, dates and charts. Extend shared behavior once and wire the real screen. A CRUD example covers listing, creation, editing, delete confirmation and feedback with in-memory page data reset on refresh. Keep service-specific tabs outside shared components.

### Navigation and appearance

- Keep language, theme, notifications and company switching in the header. Place account settings and sign-out at the bottom of the sidebar. Keep sign-in, workspace and component gallery visually consistent. Put the primary action beside the list title. Align title, tabs, toolbar and grid. Give controls on the same row consistent heights.
- Open the first allowed tab when entering a module. Base menus, tabs, direct navigation, data loading and row actions on effective permissions for the active organization. Show a dedicated access-denied view, shared missing-page and temporary-error views and a distinct failed-load state.
- On mobile, open the navigation drawer flush to the logical start edge with the brand and title inside. Use an accessible icon for switching companies. Check mobile and desktop in both RTL and LTR. Match the language menu width to its trigger, keep consistent padding and place its selected indicator at the logical end. Bind Ctrl+F to global search.
- Follow system theme initially and persist explicit toggles. Keep light and dark palettes under the same token system, including success, warning, error and information roles. Let users preview and reset account-specific light and dark primary and secondary colors. Check text alignment, placeholders and menus.
- Keep resource files nested. Pass typed resource keys to the translator. Type-check locale key parity, interpolation parameters and browser-test usage. Prefer an explicit language, then browser language, then time-zone fallback. Render offset-aware times in the user's time zone with two-digit hours and minutes.

### Actions and business forms

- Open creation or editing in a centered, dismissible shared Dialog with shell, body and footer. Preserve footer padding while scrolling. Keep the originating list in place. A row-specific edit displays one preselected disabled selector for that record. Use registered icons with localized names and hover and focus tooltips. For preview alone show a direct eye icon. Use shared overflow for several actions in a narrow layout.
- Show an error border and one translated message under the invalid field. Focus the first error on failed submission. Use Toast or contextual shared feedback for operation results and general API errors, including status when available. Announce success only after a successful response.
- Implement optional field help through `tooltipText` on the shared control. Show the icon only for meaningful content. Support pointer, keyboard and touch. Include a real example and verify labels, required markers, help icons and row alignment in both directions and widths.
- Treat organization roles as editable collections of claims. A role name, code or ID never authorizes an operation. Resolve effective claims in the active organization and scope. Enforce the action-specific claim at the endpoint and use the same permission to show the action in the client. Limit delegation to claims the actor holds. Test different names with equal grants, equal names with different grants and a role whose name sounds privileged but grants nothing.
- Compute permitted actions for each row from its resource scope and the current claims. Only render the actions column when at least one visible row has an available action. Use those same actions for the row controls. Suppress empty headers, cells and overflow menus. Test an empty action set and a mixed page.
- Use the shared LoadingSkeleton component for forms, lists, grids and settings. Load settings navigation and its form as a single unit. Keep the placeholder in their space until both are ready. Preserve filled-in controls during submission and indicate saving on the action. Verify cold entry and navigation between sections.
- Use assignable organization roles. For approvals offer people, managers and roles according to process rules. Never ask users to type internal IDs.
- Use the verified active organization's currency for ordinary pricing and transfers. Administrators choose an active monetary currency during organization setup or edit. The server resolves it and the UI shows it beside amounts. Changing the organization currency leaves historical records intact. Keep explicit currency selection for workflows such as export invoicing in that contract. A business-policy setting states whether it is active and which records it affects.
- Use TanStack Query or the established feature pattern to coordinate server state. Drive operational DataGrid page content, filtered totals and page counts from the server. Keep filter, sort, search, page and URL synchronized. See [interactive components](interactive-components.md) for layout, calendar, map, drawing surface and decision tree behaviors.

## Client language and error resources

Next.js selects the locale. The API takes no UI language argument or forwarded language header. Stored organization settings and editable tenant names are business data. The same setup request creates the same seed data in every browser locale.

Use `src/Host/ClientApp/app/i18n/api-errors.ts` for English and Persian exception messages and field guidance. The HTTP parser accepts the code and field paths. Resolve them through typed keys in `api/feedback.ts` and `api/form-feedback.ts` for forms and notifications. Use an own-property lookup. Unknown codes fall back to a localized HTTP status. Keep 401, 403 and 5xx responses generic. Do not render arbitrary server strings. Add both translations and verify key parity when adding or renaming any public exception. Test multiple locales, nested field names, unknown codes and private values.
