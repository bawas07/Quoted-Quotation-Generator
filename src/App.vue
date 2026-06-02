<script setup lang="ts">
// App shell — thin view coordinator
// Toggles between LandingView and AppView based on reactive state.
// Handles CTA events from LandingView and passes mode to AppView.

import { ref } from 'vue'
import LandingView from './components/LandingView.vue'
import AppView from './components/AppView.vue'

type View = 'landing' | 'app'
type AppMode = 'new' | 'continue' | 'upload' | null

const currentView = ref<View>('landing')
const appMode = ref<AppMode>(null)
const uploadedJson = ref<string | null>(null)

function handleCreateNew(): void {
  appMode.value = 'new'
  currentView.value = 'app'
}

function handleContinueExisting(): void {
  appMode.value = 'continue'
  currentView.value = 'app'
}

function handleUpload(jsonText: string): void {
  uploadedJson.value = jsonText
  appMode.value = 'upload'
  currentView.value = 'app'
}
</script>

<template>
  <Transition name="view-fade" mode="out-in">
    <LandingView
      v-if="currentView === 'landing'"
      @create-new="handleCreateNew"
      @continue-existing="handleContinueExisting"
      @upload="handleUpload"
    />
    <AppView
      v-else
      :mode="appMode"
      :uploaded-json="uploadedJson"
    />
  </Transition>
</template>

<style>
/* View crossfade transition */
.view-fade-enter-active,
.view-fade-leave-active {
  transition: opacity 0.4s ease;
}

.view-fade-enter-from,
.view-fade-leave-to {
  opacity: 0;
}
</style>
