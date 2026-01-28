<template>
  <div v-if="error" class="error-boundary">
    <h2>Something went wrong</h2>
    <p>{{ error.message }}</p>
    <button @click="resetError">Try again</button>
  </div>
  <slot v-else></slot>
</template>

<script setup lang="ts">
import { ref, onErrorCaptured } from 'vue'

const error = ref<Error | null>(null)

onErrorCaptured((err) => {
  error.value = err
  return false // Stop propagation
})

const resetError = () => {
  error.value = null
}
</script>

<style scoped>
.error-boundary {
  padding: 40px;
  background-color: rgba(255, 0, 0, 0.1);
  border: 1px solid rgba(255, 0, 0, 0.2);
  border-radius: 8px;
  color: #ff6b6b;
  text-align: center;
  margin: 40px 0;
}

h2 {
  color: #ff6b6b;
  margin-bottom: 16px;
}

p {
  margin-bottom: 24px;
  color: var(--text-color);
}

button {
  background-color: #ff6b6b;
  color: white;
  border: none;
}

button:hover {
  background-color: #ff5252;
}
</style>
