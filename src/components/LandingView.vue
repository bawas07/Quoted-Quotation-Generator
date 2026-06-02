<script setup lang="ts">
// Landing page — full-viewport entry point with CTAs
// Checks history (singleton) for "Continue Existing" state,
// emits events to App.vue shell for navigation.

import { computed } from 'vue'
import { useHistory } from '../composables/useHistory'
import { useToast } from '../composables/useToast'

const emit = defineEmits<{
  'create-new': []
  'continue-existing': []
  'upload': [jsonText: string]
}>()

// ── History-aware Continue Button ─────────────────────────────

const { history } = useHistory()
const { showToast } = useToast()

const historyCount = computed(() => history.value.length)
const hasHistory = computed(() => historyCount.value > 0)

const continueHint = computed(() =>
  hasHistory.value
    ? `${historyCount.value} quotation${historyCount.value !== 1 ? 's' : ''} in storage`
    : 'No saved quotations yet'
)

function handleCreateNew(): void {
  emit('create-new')
}

function handleContinueExisting(): void {
  if (!hasHistory.value) return
  emit('continue-existing')
}

// ── File Upload ───────────────────────────────────────────────

function handleUploadFile(event: Event): void {
  const input = event.target as HTMLInputElement
  const file = input.files?.[0]
  if (!file) return
  input.value = ''

  const reader = new FileReader()
  reader.onload = (ev: ProgressEvent<FileReader>) => {
    try {
      const text = ev.target?.result as string
      const data = JSON.parse(text)

      if (!data || typeof data !== 'object' || !data.schema_version) {
        showToast("Hmm, this doesn't look like a Quoted file", 'error')
        return
      }

      if (data.type === 'quotation') {
        showToast('Quotation detected — loading editor...', 'success')
      } else if (data.type === 'workspace_backup') {
        showToast(
          `Workspace backup detected — ${data.catalog?.length || 0} items, ${data.history?.length || 0} quotations`,
          'success',
        )
      } else {
        showToast("Hmm, this doesn't look like a Quoted file", 'error')
        return
      }

      // Small delay so the toast is visible before the view switch
      setTimeout(() => {
        emit('upload', text)
      }, 400)
    } catch {
      showToast("Couldn't read this file. Is it a valid JSON?", 'error')
    }
  }
  reader.readAsText(file)
}
</script>

<template>
  <div class="landing">
    <!-- NAV -->
    <nav>
      <div class="nav-brand">
        <div class="nav-brand-icon">✦</div>
        Quoted
      </div>
      <div class="nav-right">
        <span>a Quotation Generator</span>
        <span class="nav-tag">Local-first · No account</span>
      </div>
    </nav>

    <!-- HERO -->
    <section class="hero">
      <!-- LEFT -->
      <div class="hero-left">
        <div class="hero-eyebrow">
          <span class="hero-eyebrow-dot"></span>
          Quotation Generator
        </div>

        <h1 class="hero-title">
          Never forget<br>what you charged<br><em>last time.</em>
        </h1>

        <p class="hero-desc">
          Create professional quotations in minutes. <strong>Your item catalog grows automatically</strong> from every quote you send — so Logo Design is always Rp 3.500.000, not whatever you guessed last Tuesday.
        </p>

        <!-- CTAs -->
        <div class="cta-block">
          <!-- Create New -->
          <button class="cta-btn cta-primary" @click="handleCreateNew">
            <div class="cta-btn-left">
              <div class="cta-btn-icon">✦</div>
              <div class="cta-btn-text">
                <span class="cta-btn-title">Create New Quotation</span>
                <span class="cta-btn-hint">Start from a blank slate</span>
              </div>
            </div>
            <span class="cta-btn-arrow">→</span>
          </button>

          <!-- Upload JSON -->
          <button class="cta-btn cta-secondary" style="position:relative;overflow:hidden">
            <input
              type="file"
              accept=".json"
              class="cta-file-input"
              @change="handleUploadFile"
            >
            <div class="cta-btn-left">
              <div class="cta-btn-icon">↑</div>
              <div class="cta-btn-text">
                <span class="cta-btn-title">Upload JSON</span>
                <span class="cta-btn-hint">Load quotation or workspace backup</span>
              </div>
            </div>
            <span class="cta-btn-arrow">→</span>
          </button>

          <!-- Continue Existing -->
          <div class="tooltip-wrap">
            <button
              class="cta-btn"
              :class="hasHistory ? 'cta-secondary' : 'cta-disabled'"
              @click="handleContinueExisting"
            >
              <div class="cta-btn-left">
                <div class="cta-btn-icon">◷</div>
                <div class="cta-btn-text">
                  <span class="cta-btn-title">Continue Existing</span>
                  <span class="cta-btn-hint" v-html="continueHint"></span>
                </div>
              </div>
              <span class="cta-btn-arrow">{{ hasHistory ? '→' : '—' }}</span>
            </button>
            <div class="tooltip" :class="{ visible: !hasHistory }">
              No saved quotations yet. Create one first!
            </div>
          </div>
        </div>
      </div>

      <!-- RIGHT — PAPER MOCKUP -->
      <div class="hero-right">
        <div class="tpl-pills">
          <span class="tpl-pill">Classic</span>
          <span class="tpl-pill">Minimal</span>
          <span class="tpl-pill">Bold</span>
          <span class="tpl-pill">Sidebar</span>
          <span class="tpl-pill">Friendly</span>
        </div>

        <div class="paper-mockup">
          <div class="paper-shadow-2"></div>
          <div class="paper-shadow"></div>
          <div class="paper">
            <div class="paper-top">
              <div>
                <div class="paper-title">Quotation</div>
              </div>
              <div class="paper-meta">
                <div class="paper-num">QUO-001</div>
                <div class="paper-dates">
                  Issued: 2026-05-19<br>
                  Valid until: 2026-06-02
                </div>
              </div>
            </div>
            <div class="paper-parties">
              <div>
                <div class="paper-party-lbl">From</div>
                <div class="paper-party-name">Jane Doe</div>
                <div class="paper-party-detail">jane@studio.com<br>Jakarta, Indonesia</div>
              </div>
              <div>
                <div class="paper-party-lbl">Bill To</div>
                <div class="paper-party-name">Acme Corp</div>
                <div class="paper-party-detail">billing@acme.com<br>Surabaya, Indonesia</div>
              </div>
            </div>
            <table class="paper-table">
              <thead>
                <tr>
                  <th>Description</th>
                  <th style="text-align:right">Amount</th>
                </tr>
              </thead>
              <tbody>
                <tr>
                  <td>Logo Design</td>
                  <td>Rp 3.500.000</td>
                </tr>
                <tr>
                  <td>Brand Guidelines</td>
                  <td>Rp 1.500.000</td>
                </tr>
                <tr>
                  <td>Social Media Kit</td>
                  <td>Rp 2.000.000</td>
                </tr>
              </tbody>
            </table>
            <div class="paper-total">
              <span class="paper-total-label">Total</span>
              <span class="paper-total-amount">Rp 7.700.000</span>
            </div>
          </div>
        </div>
      </div>
    </section>

    <hr class="section-divider">

    <!-- FEATURES -->
    <section class="features">
      <div class="feature">
        <div class="feature-icon">📋</div>
        <div class="feature-title">Price Memory</div>
        <p class="feature-desc">Your item catalog grows from every quotation you send. Logo Design is always Rp 3.500.000. No more guessing.</p>
        <span class="feature-tag">Auto-learns on send</span>
      </div>
      <div class="feature">
        <div class="feature-icon">◐</div>
        <div class="feature-title">5 Templates</div>
        <p class="feature-desc">Classic, Minimal, Bold, Sidebar, Friendly. Same data, different skin. Switch anytime — your content stays intact.</p>
        <span class="feature-tag">Instant switching</span>
      </div>
      <div class="feature">
        <div class="feature-icon">⬡</div>
        <div class="feature-title">Truly Local</div>
        <p class="feature-desc">No account, no database, no server. Your quotations and catalog live on your machine as JSON files.</p>
        <span class="feature-tag">Your data, your files</span>
      </div>
    </section>

    <!-- FOOTER -->
    <footer>
      <div class="footer-brand">Quoted <span>| a Quotation Generator</span></div>
      <div class="footer-meta">2026</div>
      <div class="footer-links">
        <a href="https://github.com/bawas07/quoted-quotation-generator" target="_blank">GitHub</a>
        <a href="#" @click.prevent="handleCreateNew">Open App</a>
      </div>
    </footer>
  </div>
</template>

<style scoped>
/* ══ LANDING TOKENS ══ */
.landing {
  --sky:       #EBF3FA;
  --sky-mid:   #D8EAF5;
  --navy:      #1A2C3D;
  --navy-mid:  #223648;
  --navy-deep: #111E2A;
  --blue:      #4A90C4;
  --blue-dark: #357AAE;
  --blue-pale: #EBF3FA;
  --steel:     #6A8FA8;
  --cloud:     #FDFEFF;

  --text-on-dark:  #EBF3FA;
  --text-dim:      rgba(235,243,250,0.5);
  --text-dimmer:   rgba(235,243,250,0.28);
  --text-primary:  #1A2C3D;
  --text-muted:    #5A7A92;

  --border-dark:   rgba(235,243,250,0.10);
  --border-dark-h: rgba(235,243,250,0.20);
  --border-light:  #BDD4E8;

  --font-serif: 'DM Serif Display', Georgia, serif;
  --font-sans:  'DM Sans', system-ui, sans-serif;
  --font-mono:  'DM Mono', 'Courier New', monospace;

  --r-sm: 6px; --r-md: 12px; --r-lg: 18px; --r-xl: 24px;

  /* ── Layout ── */
  position: fixed;
  inset: 0;
  z-index: 1;
  font-family: var(--font-sans);
  background: var(--navy-deep);
  color: var(--text-on-dark);
  overflow-y: auto;
  overflow-x: hidden;
  -webkit-font-smoothing: antialiased;
  -moz-osx-font-smoothing: grayscale;
}

/* ══ NOISE TEXTURE ══ */
.landing::before {
  content: '';
  position: fixed;
  inset: 0;
  background-image: url("data:image/svg+xml,%3Csvg viewBox='0 0 256 256' xmlns='http://www.w3.org/2000/svg'%3E%3Cfilter id='noise'%3E%3CfeTurbulence type='fractalNoise' baseFrequency='0.9' numOctaves='4' stitchTiles='stitch'/%3E%3C/filter%3E%3Crect width='100%25' height='100%25' filter='url(%23noise)' opacity='0.03'/%3E%3C/svg%3E");
  pointer-events: none;
  z-index: 0;
  opacity: 0.4;
}

/* ══ LAYOUT WRAPPER ══ */
.page {
  position: relative;
  z-index: 1;
}

/* ══ SCROLLBAR ══ */
.landing ::-webkit-scrollbar {
  width: 4px;
}
.landing ::-webkit-scrollbar-thumb {
  background: rgba(235,243,250,.15);
  border-radius: 2px;
}

/* ══ NAV ══ */
nav {
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: 22px 48px;
  border-bottom: 1px solid var(--border-dark);
  position: sticky;
  top: 0;
  z-index: 100;
  background: rgba(17,30,42,.85);
  backdrop-filter: blur(16px);
}

.nav-brand {
  font-family: var(--font-serif);
  font-size: 20px;
  color: var(--text-on-dark);
  letter-spacing: -.4px;
  display: flex;
  align-items: center;
  gap: 10px;
}

.nav-brand-icon {
  width: 28px;
  height: 28px;
  background: var(--blue);
  border-radius: var(--r-sm);
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 13px;
  box-shadow: 0 2px 10px rgba(74,144,196,.4);
  flex-shrink: 0;
}

.nav-right {
  display: flex;
  align-items: center;
  gap: 20px;
  font-family: var(--font-mono);
  font-size: 10px;
  letter-spacing: 1.5px;
  text-transform: uppercase;
  color: var(--text-dim);
}

.nav-tag {
  padding: 4px 10px;
  border: 1px solid var(--border-dark);
  border-radius: 99px;
  font-family: var(--font-mono);
  font-size: 9px;
  letter-spacing: 1.5px;
  text-transform: uppercase;
  color: var(--text-dimmer);
}

/* ══ HERO ══ */
.hero {
  min-height: calc(100vh - 65px);
  display: grid;
  grid-template-columns: 1fr 1fr;
  align-items: center;
  gap: 0;
  padding: 0;
  position: relative;
  overflow: hidden;
}

/* left column */
.hero-left {
  padding: 80px 64px 80px 72px;
  display: flex;
  flex-direction: column;
  justify-content: center;
  position: relative;
  z-index: 2;
}

.hero-eyebrow {
  display: inline-flex;
  align-items: center;
  gap: 8px;
  font-family: var(--font-mono);
  font-size: 9px;
  letter-spacing: 2.5px;
  text-transform: uppercase;
  color: var(--blue);
  margin-bottom: 28px;
}

.hero-eyebrow-dot {
  width: 5px;
  height: 5px;
  border-radius: 50%;
  background: var(--blue);
  animation: pulse 2s ease-in-out infinite;
}

@keyframes pulse {
  0%, 100% { opacity: 1; transform: scale(1); }
  50% { opacity: .5; transform: scale(.8); }
}

.hero-title {
  font-family: var(--font-serif);
  font-size: clamp(42px, 5vw, 62px);
  line-height: 1.05;
  letter-spacing: -2px;
  color: var(--text-on-dark);
  margin-bottom: 10px;
  animation: fadeUp .7s ease both;
}

.hero-title em {
  font-style: italic;
  color: var(--blue);
}

.hero-title-sub {
  font-family: var(--font-serif);
  font-style: italic;
  font-size: clamp(28px, 3vw, 40px);
  line-height: 1.1;
  letter-spacing: -1px;
  color: var(--text-dim);
  margin-bottom: 32px;
  animation: fadeUp .7s .1s ease both;
}

@keyframes fadeUp {
  from { opacity: 0; transform: translateY(16px); }
  to { opacity: 1; transform: translateY(0); }
}

.hero-desc {
  font-size: 16px;
  color: var(--text-dim);
  line-height: 1.75;
  max-width: 440px;
  margin-bottom: 48px;
  animation: fadeUp .7s .2s ease both;
}

.hero-desc strong {
  color: var(--text-on-dark);
}

/* ══ CTA BLOCK ══ */
.cta-block {
  display: flex;
  flex-direction: column;
  gap: 10px;
  animation: fadeUp .7s .3s ease both;
  max-width: 380px;
}

.cta-btn {
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: 16px 22px;
  border-radius: var(--r-md);
  font-family: var(--font-sans);
  font-size: 14px;
  font-weight: 500;
  cursor: pointer;
  transition: all .2s;
  position: relative;
  text-align: left;
  width: 100%;
  border: none;
  background: none;
}

/* primary CTA */
.cta-primary {
  background: var(--blue);
  color: white;
  box-shadow: 0 4px 20px rgba(74,144,196,.35);
}

.cta-primary:hover {
  background: var(--blue-dark);
  box-shadow: 0 6px 28px rgba(74,144,196,.5);
  transform: translateY(-1px);
}

/* secondary CTA */
.cta-secondary {
  background: rgba(235,243,250,.07);
  color: var(--text-on-dark);
  border: 1px solid var(--border-dark-h);
}

.cta-secondary:hover {
  background: rgba(235,243,250,.12);
  border-color: rgba(235,243,250,.28);
}

/* disabled CTA */
.cta-disabled {
  background: rgba(235,243,250,.04);
  color: var(--text-dimmer);
  border: 1px solid var(--border-dark);
  cursor: not-allowed;
  position: relative;
}

.cta-disabled:hover {
  background: rgba(235,243,250,.04);
}

.cta-btn-left {
  display: flex;
  align-items: center;
  gap: 14px;
}

.cta-btn-icon {
  width: 34px;
  height: 34px;
  border-radius: var(--r-sm);
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 16px;
  flex-shrink: 0;
}

.cta-primary .cta-btn-icon {
  background: rgba(255,255,255,.15);
}

.cta-secondary .cta-btn-icon {
  background: rgba(235,243,250,.1);
}

.cta-disabled .cta-btn-icon {
  background: rgba(235,243,250,.05);
}

.cta-btn-title {
  font-size: 14px;
  font-weight: 600;
  display: block;
  margin-bottom: 2px;
  line-height: 1.2;
}

.cta-btn-hint {
  font-family: var(--font-mono);
  font-size: 10px;
  letter-spacing: .3px;
  opacity: .6;
  line-height: 1;
}

.cta-primary .cta-btn-hint {
  opacity: .75;
}

.cta-btn-arrow {
  font-size: 18px;
  opacity: .5;
  transition: all .2s;
  flex-shrink: 0;
}

.cta-primary:hover .cta-btn-arrow,
.cta-secondary:hover .cta-btn-arrow {
  opacity: 1;
  transform: translateX(3px);
}

/* hidden file input */
.cta-file-input {
  position: absolute;
  inset: 0;
  opacity: 0;
  cursor: pointer;
  width: 100%;
  height: 100%;
}

.cta-disabled .cta-file-input {
  display: none;
}

/* ══ TOOLTIP ══ */
.tooltip-wrap {
  position: relative;
}

.tooltip {
  position: absolute;
  bottom: calc(100% + 8px);
  left: 50%;
  transform: translateX(-50%) translateY(4px);
  background: var(--navy-mid);
  color: var(--text-on-dark);
  font-family: var(--font-mono);
  font-size: 10px;
  letter-spacing: .3px;
  padding: 8px 14px;
  border-radius: var(--r-sm);
  white-space: nowrap;
  border: 1px solid var(--border-dark-h);
  box-shadow: 0 4px 16px rgba(0,0,0,.3);
  opacity: 0;
  pointer-events: none;
  transition: opacity .2s, transform .2s;
  z-index: 10;
}

.tooltip::after {
  content: '';
  position: absolute;
  top: 100%;
  left: 50%;
  transform: translateX(-50%);
  border: 5px solid transparent;
  border-top-color: var(--navy-mid);
}

.tooltip-wrap:hover .tooltip.visible {
  opacity: 1;
  transform: translateX(-50%) translateY(0);
}

/* ══ HERO RIGHT — PAPER MOCKUP ══ */
.hero-right {
  position: relative;
  height: 100%;
  min-height: calc(100vh - 65px);
  display: flex;
  align-items: center;
  justify-content: center;
  padding: 60px 72px 60px 40px;
  overflow: hidden;
}

/* background glow */
.hero-right::before {
  content: '';
  position: absolute;
  width: 500px;
  height: 500px;
  background: radial-gradient(circle, rgba(74,144,196,.15) 0%, transparent 70%);
  top: 50%;
  left: 50%;
  transform: translate(-50%,-50%);
  pointer-events: none;
}

/* floating paper */
.paper-mockup {
  position: relative;
  width: 340px;
  animation: float 6s ease-in-out infinite;
}

@keyframes float {
  0%, 100% { transform: translateY(0) rotate(-1deg); }
  50% { transform: translateY(-12px) rotate(-1deg); }
}

.paper {
  background: var(--cloud);
  border-radius: var(--r-sm);
  padding: 28px 28px;
  box-shadow: 0 2px 8px rgba(0,0,0,.12),
              0 20px 60px rgba(0,0,0,.35),
              0 40px 100px rgba(0,0,0,.25);
  position: relative;
  z-index: 2;
}

/* paper accent bar */
.paper::before {
  content: '';
  position: absolute;
  top: 0;
  left: 0;
  right: 0;
  height: 3px;
  background: linear-gradient(90deg, var(--blue), var(--steel));
  border-radius: var(--r-sm) var(--r-sm) 0 0;
}

.paper-top {
  display: flex;
  justify-content: space-between;
  align-items: flex-start;
  margin-bottom: 18px;
  padding-bottom: 14px;
  border-bottom: 1.5px solid #1A2C3D;
}

.paper-title {
  font-family: var(--font-serif);
  font-size: 22px;
  color: #1A2C3D;
  letter-spacing: -.5px;
  line-height: 1;
}

.paper-meta {
  text-align: right;
}

.paper-num {
  font-family: var(--font-mono);
  font-size: 9px;
  color: #5A7A92;
  letter-spacing: 1px;
}

.paper-dates {
  font-family: var(--font-mono);
  font-size: 8px;
  color: #8AA8C0;
  line-height: 1.8;
  margin-top: 3px;
}

.paper-parties {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 16px;
  margin-bottom: 16px;
}

.paper-party-lbl {
  font-family: var(--font-mono);
  font-size: 7px;
  letter-spacing: 2px;
  text-transform: uppercase;
  color: #4A90C4;
  margin-bottom: 4px;
}

.paper-party-name {
  font-size: 10px;
  font-weight: 600;
  color: #1A2C3D;
  margin-bottom: 2px;
}

.paper-party-detail {
  font-size: 9px;
  color: #5A7A92;
  line-height: 1.6;
}

.paper-table {
  width: 100%;
  border-collapse: collapse;
  margin-bottom: 12px;
}

.paper-table thead th {
  font-family: var(--font-mono);
  font-size: 7px;
  letter-spacing: 1.5px;
  text-transform: uppercase;
  color: #8AA8C0;
  padding: 5px 6px;
  border-bottom: 1px solid #D8EAF5;
  text-align: left;
}

.paper-table thead th:last-child {
  text-align: right;
}

.paper-table tbody td {
  padding: 6px 6px;
  font-size: 9px;
  color: #1A2C3D;
  border-bottom: 1px solid #EBF3FA;
}

.paper-table tbody td:last-child {
  text-align: right;
  font-family: var(--font-mono);
  font-size: 8px;
}

.paper-table tbody tr:last-child td {
  border-bottom: none;
}

.paper-total {
  display: flex;
  justify-content: flex-end;
  padding-top: 10px;
  border-top: 1.5px solid #1A2C3D;
}

.paper-total-label {
  font-family: var(--font-mono);
  font-size: 9px;
  color: #5A7A92;
  margin-right: 20px;
}

.paper-total-amount {
  font-size: 14px;
  font-weight: 700;
  color: #1A2C3D;
  font-family: var(--font-sans);
}

/* paper shadow/behind paper */
.paper-shadow {
  position: absolute;
  bottom: -12px;
  left: 16px;
  right: 16px;
  height: 100%;
  background: rgba(74,144,196,.12);
  border-radius: var(--r-sm);
  z-index: 1;
  filter: blur(2px);
}

.paper-shadow-2 {
  position: absolute;
  bottom: -22px;
  left: 28px;
  right: 28px;
  height: 100%;
  background: rgba(74,144,196,.06);
  border-radius: var(--r-sm);
  z-index: 0;
  filter: blur(3px);
}

/* template pills floating around paper */
.tpl-pills {
  position: absolute;
  top: 50%;
  left: 50%;
  transform: translate(-50%,-50%);
  width: 500px;
  height: 500px;
  pointer-events: none;
}

.tpl-pill {
  position: absolute;
  font-family: var(--font-mono);
  font-size: 9px;
  letter-spacing: 1px;
  text-transform: uppercase;
  padding: 5px 12px;
  border-radius: 99px;
  border: 1px solid var(--border-dark-h);
  color: var(--text-dimmer);
  background: rgba(235,243,250,.05);
  animation: pillFloat 8s ease-in-out infinite;
}

.tpl-pill:nth-child(1) { top: 8%; left: 5%; animation-delay: 0s; }
.tpl-pill:nth-child(2) { top: 14%; right: 2%; animation-delay: 1.2s; }
.tpl-pill:nth-child(3) { bottom: 18%; left: 0%; animation-delay: 2.4s; }
.tpl-pill:nth-child(4) { bottom: 10%; right: 8%; animation-delay: 3.6s; }
.tpl-pill:nth-child(5) { top: 50%; left: -2%; animation-delay: 4.8s; }

@keyframes pillFloat {
  0%, 100% { transform: translateY(0); opacity: .4; }
  50% { transform: translateY(-8px); opacity: .7; }
}

/* ══ DIVIDER ══ */
.section-divider {
  border: none;
  height: 1px;
  background: linear-gradient(90deg, transparent, var(--border-dark), transparent);
  margin: 0 72px;
}

/* ══ FEATURES STRIP ══ */
.features {
  padding: 72px 72px;
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 2px;
  background: var(--border-dark);
}

.feature {
  background: var(--navy-deep);
  padding: 36px 32px;
  transition: background .2s;
}

.feature:hover {
  background: var(--navy-mid);
}

.feature-icon {
  width: 38px;
  height: 38px;
  background: rgba(74,144,196,.12);
  border-radius: var(--r-sm);
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 18px;
  margin-bottom: 18px;
  border: 1px solid rgba(74,144,196,.18);
}

.feature-title {
  font-family: var(--font-serif);
  font-size: 18px;
  color: var(--text-on-dark);
  letter-spacing: -.3px;
  margin-bottom: 10px;
}

.feature-desc {
  font-size: 13px;
  color: var(--text-dim);
  line-height: 1.75;
}

.feature-tag {
  display: inline-block;
  margin-top: 14px;
  font-family: var(--font-mono);
  font-size: 8.5px;
  letter-spacing: 1.5px;
  text-transform: uppercase;
  color: var(--blue);
  opacity: .7;
}

/* ══ FOOTER ══ */
footer {
  padding: 32px 72px;
  border-top: 1px solid var(--border-dark);
  display: flex;
  align-items: center;
  justify-content: space-between;
}

.footer-brand {
  font-family: var(--font-serif);
  font-size: 16px;
  color: var(--text-dim);
  letter-spacing: -.3px;
}

.footer-brand span {
  color: var(--blue);
}

.footer-meta {
  font-family: var(--font-mono);
  font-size: 9px;
  letter-spacing: 1.5px;
  text-transform: uppercase;
  color: var(--text-dimmer);
}

.footer-links {
  display: flex;
  gap: 20px;
  font-family: var(--font-mono);
  font-size: 9px;
  letter-spacing: 1px;
  text-transform: uppercase;
  color: var(--text-dimmer);
}

.footer-links a {
  color: inherit;
  text-decoration: none;
  transition: color .15s;
}

.footer-links a:hover {
  color: var(--text-dim);
}

/* ══ ENTRY ANIMATIONS ══ */
.hero-left > * {
  opacity: 0;
  animation: fadeUp .6s ease forwards;
}

.hero-eyebrow {
  animation-delay: .1s;
}

.hero-title {
  animation-delay: .2s;
}

.hero-title-sub {
  animation-delay: .3s;
}

.hero-desc {
  animation-delay: .4s;
}

.cta-block {
  animation-delay: .5s;
}

.hero-right {
  animation: fadeIn .8s .4s ease both;
}

@keyframes fadeIn {
  from { opacity: 0; }
  to { opacity: 1; }
}

.feature {
  animation: fadeUp .5s ease both;
}

.feature:nth-child(1) { animation-delay: .1s; }
.feature:nth-child(2) { animation-delay: .2s; }
.feature:nth-child(3) { animation-delay: .3s; }

/* ══ RESPONSIVE ══ */
@media (max-width: 900px) {
  .hero {
    grid-template-columns: 1fr;
    min-height: auto;
  }

  .hero-right {
    display: none;
  }

  .hero-left {
    padding: 60px 32px;
  }

  nav {
    padding: 18px 24px;
  }

  .features {
    grid-template-columns: 1fr;
    padding: 48px 32px;
    gap: 1px;
  }

  footer {
    flex-direction: column;
    gap: 16px;
    text-align: center;
    padding: 28px 24px;
  }

  .section-divider {
    margin: 0 24px;
  }
}
</style>
