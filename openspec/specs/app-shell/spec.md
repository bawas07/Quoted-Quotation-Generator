# App Shell

## Purpose

Provides the top-level application layout with sidebar and preview panels, enabling independent scrolling, token-based theming, reactive tab switching with functional catalog content, and catalog edit drawer overlay.

## Requirements

### Requirement: Two-column layout rendered
The application SHALL conditionally render either the landing view or the two-column editor layout based on reactive state (`currentView`). When the editor layout is active, it MUST render a flex container with 420px fixed sidebar and flexible preview filling remaining width, composed from real components.

#### Scenario: Landing view shown initially
- **WHEN** the app first loads
- **THEN** the landing view with CTAs is displayed
- **THEN** the two-column editor layout is not rendered

#### Scenario: Editor layout shown after CTA
- **WHEN** user clicks a CTA on the landing view (Create New, Continue Existing, or Upload)
- **THEN** the landing view is replaced by the two-column editor layout
- **THEN** the sidebar contains real component instances (sidebar shell, form fields, action bar)
- **THEN** the preview panel contains status bar and template switcher components

#### Scenario: Layout composed from components
- **WHEN** the app loads
- **THEN** the sidebar contains real component instances (sidebar shell, form fields, action bar)
- **THEN** the preview panel contains status bar and template switcher components

### Requirement: Columns scroll independently
Both sidebar and preview MUST have `overflow-y: auto` so one column's scroll does not affect the other.

#### Scenario: Independent scroll
- **WHEN** sidebar content overflows
- **THEN** preview panel does not scroll

### Requirement: Layout uses design tokens
All dimensions, colors, and spacing MUST reference CSS custom properties — never hardcoded values.

#### Scenario: Token-based layout
- **WHEN** the sidebar width CSS is inspected
- **THEN** it references `var(--sidebar-width)` not `420px`

### Requirement: Action bar buttons wired
The sidebar action bar MUST include real working buttons: "+ New" (with unsaved changes guard), "Download JSON", and "Upload JSON".

#### Scenario: Action buttons functional
- **WHEN** user clicks "Download JSON"
- **THEN** `exportQuotation()` is called
- **WHEN** user clicks "Upload JSON"
- **THEN** a file picker opens for JSON import

### Requirement: Reactive tab switching with functional catalog content
The sidebar SHALL support Editor/History/Catalog tabs wired to reactive state, switching visible panel content. The Catalog tab SHALL render the `CatalogPanel` component with full CRUD functionality and the `CatalogEditDrawer` overlay.

#### Scenario: Tabs switch panels
- **WHEN** user clicks the Catalog tab
- **THEN** Catalog panel is shown
#### Scenario: Catalog tab shows functional panel
- **WHEN** user clicks the Catalog tab
- **THEN** the `CatalogPanel` component is rendered with search input, item list (or empty state), and add/export/import buttons
- **THEN** the `CatalogEditDrawer` component is mounted (hidden) and slides in when triggered

### Requirement: Catalog edit drawer wired to App.vue
`App.vue` MUST include `CatalogEditDrawer.vue` as an overlay within the sidebar region. The drawer opens when triggered by the Catalog panel's Add/Edit buttons.

#### Scenario: Drawer overlays sidebar
- **WHEN** the drawer opens
- **THEN** it slides in from the left edge, overlaying the sidebar content
- **THEN** a backdrop overlay prevents interaction with sidebar content behind it

### Requirement: Sidebar action bar unchanged
The sidebar action bar (Upload JSON, Download JSON, PDF, New) MUST remain unchanged from M1. The catalog tab has its own action buttons within `CatalogPanel`.

#### Scenario: Action bar unaffected
- **WHEN** user switches to Catalog tab
- **THEN** the sidebar bottom action bar still shows the M1 action buttons (Upload, JSON, PDF, New)

### Requirement: View transition animation
The switch between landing view and editor layout SHALL animate via a crossfade transition.

#### Scenario: Landing fades out, editor fades in
- **WHEN** the view changes from landing to editor
- **THEN** the landing view fades out over ~400ms
- **THEN** the editor layout fades in over ~400ms
- **THEN** the two views do not overlap during the transition (out-in mode)

#### Scenario: No transition on initial load
- **WHEN** the app first mounts with the landing view
- **THEN** no enter transition plays (the landing view appears immediately)
