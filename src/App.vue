<template>
  <header>
    <div class="wrapper">
      <nav>
        <RouterLink to="/" class="brand">
          <img src="/logo.svg" alt="Logo" class="logo-icon" />
          Tech Blog
        </RouterLink>
        <div class="nav-links">
          <RouterLink to="/">Blog</RouterLink>
          <a href="#" target="_blank">Twitter</a>
          <a href="#" target="_blank">GitHub</a>
        </div>
      </nav>
    </div>
  </header>

  <main>
    <ErrorBoundary>
      <Suspense>
        <template #default>
          <RouterView />
        </template>
        <template #fallback>
          <div class="loading-container">
            <div class="spinner"></div>
          </div>
        </template>
      </Suspense>
    </ErrorBoundary>
  </main>

  <footer>
    <p>© 2026 Simple Blog App. All rights reserved.</p>
  </footer>
</template>

<script setup lang="ts">
import { RouterLink, RouterView } from 'vue-router'
import ErrorBoundary from './components/ErrorBoundary.vue'
</script>

<style scoped>
header {
  position: sticky;
  top: 0;
  z-index: 100;
  background-color: rgba(0, 0, 0, 0.8);
  backdrop-filter: blur(10px);
  border-bottom: 1px solid var(--border-color);
  padding: 1rem 0;
}

.wrapper {
  max-width: 900px;
  margin: 0 auto;
  padding: 0 24px;
}

nav {
  display: flex;
  justify-content: space-between;
  align-items: center;
}

.brand {
  font-weight: 700;
  font-size: 1.1rem;
  letter-spacing: -0.02em;
  display: flex;
  align-items: center;
  gap: 10px;
}

.logo-icon {
  width: 24px;
  height: 24px;
  border-radius: 4px;
}

.nav-links {
  display: flex;
  gap: 24px;
}

.nav-links a {
  font-size: 0.95rem;
  color: var(--text-secondary);
}

.nav-links a:hover, .nav-links a.router-link-active {
  color: var(--text-color);
  opacity: 1;
}

main {
  flex: 1;
  width: 100%;
  max-width: 900px;
  margin: 0 auto;
  padding: 40px 24px;
  box-sizing: border-box;
}

footer {
  text-align: center;
  padding: 40px 0;
  color: var(--text-secondary);
  font-size: 0.85rem;
  border-top: 1px solid var(--border-color);
  margin-top: auto;
}

.loading-container {
  display: flex;
  justify-content: center;
  padding: 100px 0;
}

.spinner {
  border: 2px solid var(--border-color);
  border-top: 2px solid var(--accent-color);
  border-radius: 50%;
  width: 24px;
  height: 24px;
  animation: spin 0.8s linear infinite;
}

@keyframes spin {
  0% { transform: rotate(0deg); }
  100% { transform: rotate(360deg); }
}
</style>
