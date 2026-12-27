# HTTP contracts, identity and the Saapp client

## Register routes and JSON once

The Host owns `/api/v1`. In each module's `ServiceCollectionExtensions`, pass its own namespace name to `AddHttpModule`, for example `nameof(Owl.Fulfillment)`. The framework derives kebab-case. Verify multiword names against the public route and module activation. Map relative feature routes with static `Map`. Avoid a per-endpoint `public string Module =>` property. Keep ClientApp, OpenAPI, Location, documentation, saved requests and Postman on the same versioned path, such as `POST /api/v1/identity/sign-in`.

Keep compatible changes on the current version. For a breaking change identify the migration path for existing consumers and the new group, for example `/api/v2`. Health and OpenAPI documents have their own deployment paths.

Follow the Octopus principle of configuring enum handling at HTTP registration. Octopus uses controller JSON options. Owl Minimal APIs use `ConfigureHttpJsonOptions`. Use the existing `AddOwlHttpJson` registration once. The central policy is equivalent to the following example.

```csharp
services.ConfigureHttpJsonOptions(options =>
    options.SerializerOptions.Converters.Add(
        new JsonStringEnumConverter(JsonNamingPolicy.SnakeCaseLower, allowIntegerValues: false)));
```

Use the shared converter when it already exists. No body-rewriting middleware is needed for enum binding. All supported enums automatically use snake_case strings for requests and responses. Reject numbers, numeric strings and unknown names. Never decorate individual enums or properties with `JsonConverter` or `JsonStringEnumMemberName`. Avoid custom per-type converters for compound workflow identifiers. A combined workflow code is a boundary representation of a typed domain key. Parse it in the request mapper and expose its canonical value in the response. Carry typed values internally. Preserve existing persisted JSON and test both directions, including reviewer and condition field names. Keep permission-only fields internal and expose a dedicated HTTP response. Avoid `JsonIgnore` on domain models to shape an API.

## Bind, authorize and respond

1. Put typed transport models in `Presentation/Http/<Feature>/Models`. Use `<Verb><AggregateSingular>Request` and keep word order consistent with [commands and handlers](architecture-and-modeling.md). Bind simple query parameters by name, then construct the request at the endpoint.
2. Use `PagedRequest` and `PagedResponse<T>` over HTTP and `PaginationFilter` and `PagedData<T>` in queries. For example `GetProductRequest` maps to `GetProductItemsByFilterQuery`, which returns `PagedData<ProductItemModel>` for a `PagedResponse<ProductItemResponse>`. Validate page, sort and direction at the boundary. Count and sort the identical authorized filtered set before paging.
3. Enforce both authentication and authorization before dispatch. In Owl, `HttpEndpoints.MapModuleEndpoints` applies `RequireAuthorization()` to the protected module group. Let the registered authentication scheme establish `OrganizationSession`. The endpoint must enforce its specific action with `RequireOrganizationClaim` or a scoped policy and authorize the exact organization, warehouse, section or other resource involved. A valid session alone cannot grant an action. Check every alternate route, internal command, job and consumer before moving a guard. Preserve a trusted internal boundary for commands without HTTP exposure. Do not expose a new endpoint merely to authorize an internal use case.
4. Avoid `Authorization.StartsWith("Bearer ")`. Never parse a Bearer prefix by hand, authenticate twice, append duplicate headers or fetch the same general claim list in the handler. Reject unauthorized calls before the handler executes. Maintain organization filters in repositories and queries. Keep domain decisions such as self-approval, assignment and a valid state transition in the aggregate. If the resource can change between authorization and execution, carry the authorized resource identity or version into the command and reject a stale change.
5. Validate by actual document type, user organization and operation across lists, details, edits, attachments, downloads and status changes. Match client and API behavior. Exercise the mapped routes in memory with controlled identities. Check anonymous access (401), a disabled module or missing permission (403), an out-of-scope resource (403 or a non-disclosing 404) and the granted path. Assert zero dispatches of the protected operation for every denial and exactly one on success. Verify direct URLs, single rights and combined rights.
6. Collect independent shape errors using `ValidationProblem` with real JSON field names and readable sentences. Define each business validation once in the owner. `OwlDomainExceptionHandler` maps typed exceptions to safe `ProblemDetails`. Preserve public parameter names, status codes and stable problem identifiers. Keep private parameters, technical exceptions, dotted translation keys and invented replacement codes out of responses. The client can use status and field name to localize feedback. Unexpected failures belong at the Host boundary.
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
- Use assignable organization roles. For approvals offer people, managers and roles according to process rules. Never ask users to type internal IDs.
- Use the verified active organization's currency for ordinary pricing and transfers. Administrators choose an active monetary currency during organization setup or edit. The server resolves it and the UI shows it beside amounts. Changing the organization currency leaves historical records intact. Keep explicit currency selection for workflows such as export invoicing in that contract. A business-policy setting states whether it is active and which records it affects.
- Use TanStack Query or the established feature pattern to coordinate server state. Drive operational DataGrid page content, filtered totals and page counts from the server. Keep filter, sort, search, page and URL synchronized. See [interactive components](interactive-components.md) for layout, calendar, map, drawing surface and decision tree behaviors.

## Request language during setup

Read `Accept-Language` through `RequestLanguageExtensions.GetAcceptedLanguage` at the initial setup, provisioning and authenticated organization endpoints. Honor quality weights, regional forms and preference order. Exclude zero-weight choices. Forward just the accepted language header and the explicitly required setup credentials from Next.js. Never copy an entire incoming header collection. Store the typed `OrganizationLanguage?` request preference separately from the language saved for the organization. Resolve missing or unsupported choices from the shared localization resource. Do not hardcode a default in a seed, endpoint or application handler.
