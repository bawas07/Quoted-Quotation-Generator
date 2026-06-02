## Why

The app currently boots directly into the quotation editor with no onboarding. Users who land on the page for the first time see an empty editor with no context. The landing page already exists as `docs/landing-page.html` with a polished design, CTAs for new/continue/upload flows, and a localStorage check for existing work — but it's a standalone HTML file disconnected from the Vue app. Merging it in eliminates the disconnect and provides a smooth entry experience.

## What Changes

- **New**: `LandingView.vue` component — the full landing page as a Vue SFC, migrated from `docs/landing-page.html` with reactive wiring to the app's singleton composables
- **New**: View toggle in `App.vue` — a reactive `currentView` ref switches between `LandingView` and `AppView` with a `<Transition>` crossfade
- **New**: `AppView.vue` component — extraction of the current App.vue content (sidebar + preview + all composable wiring) into its own component to keep App.vue thin
- **Modified**: `App.vue` — reduced from ~617 lines to ~50-line shell that toggles views and coordinates CTA-to-editor navigation
- **Modified**: `global.css` — `overflow: hidden` moved from `body` to `.app` class so the landing view can manage its own scroll
- **New**: CTA flows — "Create New" opens a fresh blank quotation, "Continue Existing" opens the editor with the History tab pre-selected, "Upload JSON" processes file import and navigates to editor

## Capabilities

### New Capabilities
- `landing-view`: The landing page as a full-viewport Vue component with hero section, three CTAs (Create New, Upload JSON, Continue Existing), feature highlights, and localStorage-aware "Continue Existing" button state. Includes paper mockup animation, noise texture, and entry animations.

### Modified Capabilities
- `app-shell`: The app shell SHALL conditionally render either the landing view or the two-column editor layout based on reactive state, instead of always rendering the editor layout directly. A crossfade transition animates the switch between views.

## Impact

- **Files created**: `src/components/LandingView.vue`, `src/components/AppView.vue`
- **Files modified**: `src/App.vue` (major reduction), `src/styles/global.css` (minor: move overflow to `.app`)
- **Deletions**: `docs/landing-page.html` (optional — remove stale standalone file)
- **Composables affected**: `useHistory()` (LandingView reads history count), `useToast()` (LandingView shows toasts for upload feedback)
- **No new dependencies**: Uses existing Vue `<Transition>`, no Vue Router added
- **No API changes**: Purely frontend component restructuring
