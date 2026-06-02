# Landing View

## Purpose

Provides a full-viewport landing page that greets users on app load with a branded hero section, three CTAs (Create New, Upload JSON, Continue Existing), a decorative paper mockup animation, feature highlights, and entry animations — enabling user onboarding and navigation to the editor.

## Requirements

### Requirement: Landing view renders full-viewport
The `LandingView` component SHALL render a full-viewport overlay with dark navy background, noise texture, and scrollable content sections (nav, hero, features, footer).

#### Scenario: Landing view fills viewport
- **WHEN** the app loads and `LandingView` is active
- **THEN** the landing view covers the entire viewport with `position: fixed; inset: 0`
- **THEN** the background is `var(--navy-deep)` (#111E2A)
- **THEN** a noise texture pseudo-element overlays the viewport

#### Scenario: Landing view scrolls independently
- **WHEN** landing page content exceeds viewport height
- **THEN** the landing view scrolls vertically via `overflow-y: auto`
- **THEN** body-level scroll is not triggered

### Requirement: Hero section with CTAs
The landing view SHALL display a hero section with three call-to-action buttons: "Create New Quotation", "Upload JSON", and "Continue Existing".

#### Scenario: All CTAs visible
- **WHEN** the landing view is rendered
- **THEN** "Create New Quotation" button is visible and enabled
- **THEN** "Upload JSON" button is visible with a hidden file input accepting `.json` files
- **THEN** "Continue Existing" button is visible

#### Scenario: Create New clicked
- **WHEN** user clicks "Create New Quotation"
- **THEN** the component emits a `create-new` event

#### Scenario: Upload JSON file selected
- **WHEN** user selects a `.json` file via the upload button's file input
- **THEN** the file is read as text
- **THEN** if valid JSON, the component emits an `upload` event with the JSON string
- **THEN** if invalid JSON, a toast error is shown and no event is emitted

#### Scenario: Continue Existing enabled when history exists
- **WHEN** history contains one or more quotations (from `useHistory()` singleton)
- **THEN** the "Continue Existing" button shows secondary (enabled) styling
- **THEN** the button hint displays the count (e.g., "3 quotations in storage")
- **THEN** clicking the button emits a `continue-existing` event

#### Scenario: Continue Existing disabled when history empty
- **WHEN** history is empty (from `useHistory()` singleton)
- **THEN** the "Continue Existing" button shows disabled styling with `cursor: not-allowed`
- **THEN** a tooltip appears on hover: "No saved quotations yet. Create one first!"
- **THEN** clicking the button does NOT emit the `continue-existing` event

#### Scenario: History check on mount
- **WHEN** `LandingView` mounts
- **THEN** the "Continue Existing" button state immediately reflects the current history count from `useHistory()`

### Requirement: Paper mockup animation
The hero section's right column SHALL display a floating paper mockup with layered shadow effects and animated template name pills.

#### Scenario: Paper mockup visible
- **WHEN** viewport width is greater than 900px
- **THEN** the paper mockup is visible in the right hero column
- **THEN** the paper floats with a 6-second CSS animation
- **THEN** template name pills orbit around the paper

#### Scenario: Paper mockup hidden on narrow viewport
- **WHEN** viewport width is 900px or less
- **THEN** the right hero column is hidden

### Requirement: Features section
The landing view SHALL display a three-column features strip below the hero section with a divider separating them.

#### Scenario: Features strip displayed
- **WHEN** the landing view is rendered
- **THEN** three features are displayed: "Price Memory", "5 Templates", "Truly Local"
- **THEN** each feature has an icon, title, description, and tag
- **THEN** a horizontal divider separates the features section from the hero

### Requirement: Landing page entry animations
Content sections SHALL animate into view on mount with staggered fade-up animations.

#### Scenario: Staggered animations on load
- **WHEN** `LandingView` mounts
- **THEN** hero left content (eyebrow, title, subtitle, description, CTAs) fade up with staggered delays
- **THEN** hero right column fades in
- **THEN** feature cards fade up with staggered delays
