## 1. Extract AppView.vue

- [ ] 1.1 Create `src/components/AppView.vue` by moving the entire `<script setup>`, `<template>`, and scoped `<style>` from `src/App.vue` into the new file
- [ ] 1.2 Add `mode` and `uploadedJson` props to AppView.vue:
  - `mode`: `'new' | 'continue' | 'upload' | null` (default `null`)
  - `uploadedJson`: `string | null` (default `null`)
- [ ] 1.3 Add `onMounted` logic in AppView.vue: if `mode === 'continue'`, set `activeTab` to `'history'`; if `mode === 'upload'` and `uploadedJson` is set, parse and route the JSON (quotation vs workspace)
- [ ] 1.4 Verify AppView.vue compiles and all existing functionality works (no behavior change in isolation)

## 2. Refactor App.vue to shell

- [ ] 2.1 Replace `src/App.vue` content with a thin shell: import `LandingView` and `AppView`, define `currentView` ref (`'landing' | 'app'`), `appMode` ref, `uploadedJson` ref
- [ ] 2.2 Add `handleCreateNew`, `handleContinueExisting`, `handleUpload(jsonText)` functions that set `appMode`, `uploadedJson`, and switch `currentView` to `'app'`
- [ ] 2.3 Add `<Transition name="view-fade" mode="out-in">` wrapping `<LandingView v-if>` / `<AppView v-else>`
- [ ] 2.4 Define `.view-fade-enter-active`, `.view-fade-leave-active` (400ms opacity transition), `.view-fade-enter-from` / `.view-fade-leave-to` (opacity: 0) in a non-scoped `<style>` block
- [ ] 2.5 Verify the editor still works identically after refactor (open app, create quote, toggle tabs, export)

## 3. Move body overflow to .app class

- [ ] 3.1 In `src/styles/global.css`, remove `overflow: hidden` from the `body` rule
- [ ] 3.2 In `src/styles/layout.css`, add `overflow: hidden` to the `.app` rule
- [ ] 3.3 Verify editor scroll behavior is unchanged (sidebar scrolls, preview scrolls, no double scrollbar on body)

## 4. Create LandingView.vue — template and styles

- [ ] 4.1 Create `src/components/LandingView.vue` with `<script setup lang="ts">` and `<style scoped>` blocks
- [ ] 4.2 Migrate the full HTML structure from `docs/landing-page.html`: `<nav>`, `<section class="hero">` (left + right), `<hr class="section-divider">`, `<section class="features">`, `<footer>` — all wrapped in a root `<div class="landing">`
- [ ] 4.3 Migrate all CSS from `docs/landing-page.html` `<style>` into the scoped block, adapting selectors:
  - `body::before` → `.landing::before` (noise texture, `position: absolute`)
  - `:root` tokens → define on `.landing` class
  - `body` base styles → apply to `.landing`
  - All other selectors prefix with `.landing` or leave as-is if scoped context handles it
- [ ] 4.4 Move the paper mockup HTML and floating pills into the hero-right column
- [ ] 4.5 Verify the landing page renders visually identical to `docs/landing-page.html` (open in browser, compare side by side)

## 5. Wire LandingView CTAs

- [ ] 5.1 Add `defineEmits` for `create-new`, `continue-existing`, `upload` (payload: `jsonText: string`)
- [ ] 5.2 Wire "Create New Quotation" button to emit `create-new` on click
- [ ] 5.3 Wire hidden file input to read selected `.json` file as text, validate JSON, emit `upload` with the JSON string or show toast error
- [ ] 5.4 Import `useToast` singleton, show toast for upload success/error feedback
- [ ] 5.5 Declare `emit` and replace inline `onclick` handlers with `@click` Vue bindings

## 6. Wire "Continue Existing" with useHistory

- [ ] 6.1 Import `useHistory` singleton in LandingView.vue, destructure `history` ref
- [ ] 6.2 Compute `historyCount` from `history.value.length`
- [ ] 6.3 Conditionally apply `.cta-disabled` class and tooltip visibility based on `historyCount === 0`
- [ ] 6.4 Display history count badge in button hint when count > 0 (e.g., "3 quotations in storage")
- [ ] 6.5 Guard click handler: only emit `continue-existing` when history count > 0
- [ ] 6.6 Verify by opening app with history → "Continue Existing" enabled; clear localStorage → disabled with tooltip

## 7. Wire upload flow end-to-end

- [ ] 7.1 LandingView emits `upload` with JSON string when valid JSON file is selected
- [ ] 7.2 App.vue stores JSON string in `uploadedJson` ref, sets `appMode = 'upload'`, switches to AppView
- [ ] 7.3 AppView's `onMounted` reads `uploadedJson` prop, parses it, checks `type` field:
  - `type === 'workspace_backup'` → call `importWorkspaceData()`
  - Otherwise → parse as quotation, call `loadQuotation()` and `addToHistory()`
- [ ] 7.4 Verify upload of a `.json` quotation file → editor opens with loaded quotation
- [ ] 7.5 Verify upload of a workspace backup → catalog and history restored, toast shown
- [ ] 7.6 Verify upload of invalid JSON → toast error shown in LandingView, view does not switch

## 8. Polish and cleanup

- [ ] 8.1 Remove `docs/landing-page.html` (or move to `docs/archive/` if preferred)
- [ ] 8.2 Test full flow: fresh load → Create New → editor → back/refresh → "Continue Existing" → history tab → load entry
- [ ] 8.3 Test responsive: narrow viewport (≤900px) → paper mockup hidden, features stack vertically
- [ ] 8.4 Verify no console errors, no TypeScript errors (`npx vue-tsc --noEmit`)
- [ ] 8.5 Run existing test suite to confirm no regressions (`npm test`)
