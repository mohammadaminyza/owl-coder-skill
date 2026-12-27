# Saapp interactive components

## One shared implementation

Implement behavior in `app/ui` and demonstrate it in the development `/components` gallery. Verify the feature consumes that same component. If an example works but Catalog or Settings does not, trace the real import and props. Keep demo state and business-specific tabs in callers. Avoid separate application routes or menu items solely for map, canvas or tree demonstrations.

Use shared buttons, inputs, dropdowns, modals, tooltips and focus styles. Choose readable semantic colors for approval, warning, error and selection in both themes. Avoid decorative pink, purple or unrelated colors merely to fill space. Check hover, focus, disabled, busy, selected and reduced-motion behavior across RTL and LTR. Document registered names and valid scenarios in the icon gallery. Use the common view, edit, delete, draw, location and map tool icons. Provide accessible names and localized tooltips on focus and hover. A single preview action uses a visible eye. Editing and delete confirmation use the standard dialog and footer.

## Grids and filters

1. Separate title and actions from shared filters. Use adjacent controls for short option sets. When labels or option counts crowd the row, keep primary choices visible and put the rest in one menu. Show the selected name after closing. Start lightweight settings subsections at the logical start. Use one page for related document types, show only permitted types and omit the switch for a single permitted type.
2. Start search as one icon. Expand the same control along its current axis with a restrained transition, move focus into the field and close with Escape. Respect reduced motion and RTL. Debounce real requests, cancel stale results and reset to page one for a new search or page size. Apply size changes immediately.
3. Preserve the grid title and headers during filtering, searching and paging. Use shared row skeletons. Keep loading, empty, error and retry distinct. Open a dismissible details dialog immediately with content skeletons. When browser checks are requested, simulate slow responses and test accessibility and reduced motion.
4. Number rows using page offset. Click for single-column sorting and Shift-click for multiple columns with visible precedence. Apply the same priorities and a stable tie-breaker across the full filtered result on the server.
5. Use square page-number buttons, previous and next controls and ellipses over long gaps. On desktop place row count at logical start, page numbers centered and result count at logical end. In Persian that means right, center and left. Center pagination on the next row when narrow.
6. Share the print, PDF and Excel export path. Exclude action columns and controls. For all-results exports use the same authorized server filters and ordering. Clearly label a page-only export when that is all the client has.
7. Display authorized event history through the common dialog. Show the localized change, timestamp and actor. Keep a purpose-built status view only for workflows that supply actual status changes. Do not infer a transition, expiration or user from missing data.

## Selectors, forms and steps

- Use the shared typed single- or multi-select for local and paginated options. Reuse display, search, selection retention and value mapping for recurring concepts such as product, trade class, activity type and currency. Keep each workflow's authorized source. An open vocabulary supports earlier choices and a custom value.
- Search inside the dropdown and load subsequent pages on scroll. Cancel superseded requests. Show loading, error, end and empty states. Preserve selected values after search, close and pagination. Brand and category require two independent backend-backed controls. When removing unrelated fields, review UI, request, query, owner and EF model together.
- Match a field menu to its control width. Give a small button's menu enough width to read. Choose above or below based on space and use internal scrolling. Keep option text and indicator on one row. Test long labels, short screens, both directions, Escape, Enter, Tab and focus return.
- Use Switch for independent boolean settings. Use the appropriate grouped-choice or explicit confirmation control for other tasks. Route client and server errors through the shared form with one translated inline message. Avoid native browser validation bubbles.
- Use one numbered step display. Header clicks and Continue share the same validator. Back is unrestricted. Enable a destination only when every prior step is valid. Recompute after every edit. Place organization currency beside language and modules under the relevant business group.

## Dates, time and addresses

Choose Gregorian, Solar Hijri or lunar calendars from the active locale and supported system settings. Ordinary forms have no additional calendar-type selector or duplicate value label. The date field opens an aligned popover. Clicking the month or year title opens that picker. Use short weekday labels and square mobile day cells. Follow the shared storage and time-zone contract.

Use the common 24-hour time picker with a gallery example. Verify viewport margins, placement and keyboard navigation inside a scrolling mobile form. Keep all controls reachable. Escape closes the active picker first and returns focus to its field.

Use the shared address picker. Opening an existing address shows its current details and coordinates. A distinct postal-code search changes the selection. Populate the form directly on a unique match. Open the map as a separate step in the same picker and preserve the draft on return. Show address, postal code and point together in the parent control. Warehouse introduction requires location immediately after postal code. Validate coordinates as a pair on the server during creation or assignment. Save them with the owning address.

## Maps and drawing surfaces

Use a real geographic world view with pan and zoom. Provide bounds, tiles, theme, initial center, GeoJSON, tool availability and controls via props or a provider. The Tehran example supplies real municipal district geometry separately. Tapping or clicking a district fills the selected polygon in its target color. Avoid map-wide white outlines from focus or selection styles.

| Mode | Behavior |
| --- | --- |
| Area selection and drawing | On a shared map surface enable multiple existing districts, subdivision display, lines, polygons, undo, cancel, clear and geometry submission according to props. |
| Point selection | Use a separate API. Distinguish selected point and live GPS point. Put My location on the left in Persian. Ask permission on use, center on the result, report denied or unavailable data and clear the location watch on unmount. |
| Technical drawing | Keep this separate from map geometry. Configure line, rectangle, polygon, object, move and delete tools independently. Accept initial content and expose selection and output. The caller associates equipment, locations and business layouts. |

Check click, select and cancel, pan, pointer-centered wheel zoom, touch, pinch, arrow keys, Escape, dragging and pointer cancellation for each active mode. Double-click completes a drawn line or polygon once. Avoid duplicate final vertices and concurrent map zoom. Preserve page scrolling around the map.

Keep sales routes, distribution routes, sales-center coverage and warehouse coverage in the owning process. A coverage area can contain several existing districts, polygons or both. The backend computes overlap on valid GeoJSON in a shared SRID with a documented formula and configured threshold. Inspect the actual Octopus implementation if it solves the same problem. The linking endpoint must return the authorized organizational scope and visible sales-center and warehouse relationship.

## Decision tree

Center the layout with legible node spacing, visible connectors, precise branch labels and readable semantic colors in light and dark themes. Show Add stage beside the canvas. Support dragging onto a branch or canvas and equivalent keyboard selection and movement. Use shared fields, dropdowns and buttons for node and branch properties. Show the name and current stage. Reveal internal codes only when needed. Confirm changes through the versioned Workflow API. The component demo must never execute a real organization's approvals. Follow [workflow ownership](domain-boundaries-and-workflows.md).
