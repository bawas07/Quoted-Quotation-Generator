## Context

The quotation generator currently boots directly into the editor (`App.vue` → sidebar + preview). A polished landing page exists at `docs/landing-page.html` as a standalone HTML file with inline CSS and vanilla JS — same design tokens, same Google Fonts, same localStorage key (`quoted_history`). The two are disconnected: the landing page redirects to `/app` with URL params, simulating navigation.

The app uses singleton composables (`useHistory`, `useCatalog`, `useToast`, `useTemplate`) that share module-level state. `useQuotation` is NOT a singleton — each call creates new refs. This shapes where composable instances live.

## Goals / Non-Goals

**Goals:**
- Merge the landing page into the Vue app as a view toggled by reactive state
- Achieve smooth crossfade transition between landing and editor views via `<Transition>`
- Keep App.vue thin (~50 lines) by extracting editor content to AppView.vue and landing content to LandingView.vue
- "Continue Existing" CTA checks localStorage via the singleton `useHistory()` in the same JS context
- Upload JSON flow handled end-to-end: LandingView reads file → sends JSON string to AppView → AppView processes

**Non-Goals:**
- No Vue Router added — two views don't justify it
- No changes to composable APIs or storage schema
- No changes to the editor tabs, preview panel, or template system
- No responsive redesign of the landing page (migrate the existing responsive CSS as-is)
- No analytics, no A/B testing, no feature flags

## Decisions

### Decision 1: Three-component architecture

**Chosen**: `App.vue` (shell) + `LandingView.vue` (landing page) + `AppView.vue` (editor). Each under 600 lines.

**Alternatives considered**:
- **Single App.vue with `v-if`** → Files would exceed 1200 lines, breaking the 1000-line red flag limit. Harder to reason about 600 lines of landing CSS mixed with 600 lines of editor logic.
- **Dynamic import / async components** → Over-engineering. Both views are core app entry points, not lazy-loaded features. Simpler to bundle together.

**Rationale**: Separation of concerns. Each component has one purpose. App.vue becomes a coordinator, not a monolith.

### Decision 2: Singleton composables called from both views

**Chosen**: Both `LandingView.vue` and `AppView.vue` call `useHistory()` and `useToast()` directly. Module-level singleton state is shared automatically.

**Alternatives considered**:
- **App.vue instantiates composables, passes via props** → Massive prop drilling. AppView needs 10+ composable return values. Would make App.vue nearly as big as the current version.
- **provide/inject** → Adds indirection without benefit. Singleton composables already act as a dependency injection mechanism.

**Rationale**: `useHistory()`, `useCatalog()`, `useToast()` are already singletons. Calling them from multiple components is safe and idiomatic — they return the same underlying refs. `useQuotation()` is NOT a singleton, so it lives only in AppView where editor state belongs.

### Decision 3: CSS token isolation via `.landing` container

**Chosen**: LandingView defines its own CSS custom properties scoped to `.landing` (not `:root`). This preserves the landing page's visual identity without mutating shared tokens.

**Alternatives considered**:
- **Update `tokens.css` to match landing page values** → Would subtly change the editor UI (border radii, opacity values). Risky and unnecessary.
- **Use `:root` tokens in landing page** → Landing page would look different from the standalone HTML. Defeats the purpose of migration.

**Rationale**: The landing page has slightly different token values (`--text-dim: 0.5` vs `0.42`, `--r-sm: 6px` vs `5px`) that are intentional to its aesthetic. Scoping tokens to `.landing` keeps both designs intact with zero migration risk.

### Decision 4: Noise texture on `.landing::before` instead of `body::before`

**Chosen**: The SVG noise texture pseudo-element is scoped to `.landing::before` with `position: absolute`, scrolling with the landing page content.

**Rationale**: The standalone HTML uses `body::before` with `position: fixed` — a global effect. In the Vue app, the noise should only appear when LandingView is active. Using `.landing::before` scopes it correctly. `position: absolute` (relative to `.landing`) keeps the texture scroll-synced; fixed positioning would persist during the crossfade transition.

### Decision 5: CTA-to-editor navigation via props, not URL params

**Chosen**: LandingView emits events (`create-new`, `continue-existing`, `upload`). App.vue sets `appMode` and `uploadedJson` props on AppView. AppView reads props on mount.

**Alternatives considered**:
- **URL query params (`?mode=continue`)** → Adds Vue Router or manual URL parsing. The landing page's standalone JS used this pattern, but it's a workaround for the HTML-only context. In Vue, props are more natural.
- **sessionStorage for all CTA data** → The upload flow already uses sessionStorage in the standalone version for passing file data. Still useful for large JSON payloads (file content), but overkill for mode flags.

**Rationale**: Props are the simplest IPC between parent and child components. The upload file content (~KB of JSON) fits fine as a prop. sessionStorage is reserved for edge cases where the payload is large, but that's not needed for the current implementation.

### Decision 6: "Continue Existing" opens History tab, not latest entry

**Chosen**: Clicking "Continue Existing" switches to AppView with the History tab pre-selected (`activeTab = 'history'`). The user picks which quotation to load.

**Alternatives considered**:
- **Auto-load latest entry** → Convenient but surprising. User might want their second-to-last quotation. History tab gives them choice. Less code to auto-load anyway.

**Rationale**: Explicit over implicit. The History tab already works — just preselect it.

## Risks / Trade-offs

| Risk | Mitigation |
|------|-----------|
| **Transition flicker**: Noise texture or body background may flash during crossfade | `<Transition mode="out-in">` ensures LandingView fully unmounts before AppView mounts. No overlap. |
| **`body { overflow: hidden }` removal breaks editor scroll** | Move the rule to `.app` class (AppView's root). Editor layout is unaffected. Landing view manages its own scroll via `.landing { overflow-y: auto }`. |
| **LandingView toast and AppView toast clash** | They share the same `useToast()` singleton → same `AppToast` component → same toast queue. Safe. |
| **Google Fonts FOUT on first load** | Fonts are preloaded in `index.html` via `<link rel="preconnect">` and full font-face definitions. No change needed. |
| **LandingView file upload duplicates AppView import logic** | LandingView only reads the file and emits the JSON text. All parsing, validation, and routing (quotation vs workspace backup) happens in AppView's existing `handleImportFile` / `importWorkspaceData`. No duplication. |
| **`resetQuotation()` called twice** (once at AppView mount, once at "Create New") | AppView mounts with `useQuotation(initialNextNumber)` which already creates a fresh quotation. When mode is `'new'`, AppView does nothing extra — the default state is correct. |
