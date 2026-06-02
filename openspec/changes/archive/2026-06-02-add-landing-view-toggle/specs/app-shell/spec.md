## MODIFIED Requirements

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

## ADDED Requirements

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
