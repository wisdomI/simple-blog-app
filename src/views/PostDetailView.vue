<template>
  <div class="post-detail-container">
    <RouterLink to="/" class="back-link">
      <svg xmlns="http://www.w3.org/2000/svg" width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><line x1="19" y1="12" x2="5" y2="12"></line><polyline points="12 19 5 12 12 5"></polyline></svg>
      All Posts
    </RouterLink>

    <article v-if="post" class="post-content">
      <header class="post-header">
        <h1>{{ post.title }}</h1>
        <div class="meta">
          <span v-if="post.publishedAt">{{ new Date(post.publishedAt).toLocaleDateString(undefined, { year: 'numeric', month: 'long', day: 'numeric' }) }}</span>
          <span v-if="post.author" class="separator">•</span>
          <span v-if="post.author">By {{ post.author }}</span>
        </div>
      </header>

      <div class="featured-image">
        <img 
          :src="post.featuredImage || `https://picsum.photos/seed/${id}/800/400`" 
          :alt="post.title"
          @error="handleImageError"
        />
      </div>

      <div v-html="post.content" class="content-body"></div>
    </article>
  </div>
</template>

<script setup lang="ts">
import { useRoute } from 'vue-router'

const route = useRoute()
const id = route.params.id

// Top-level await for Suspense
const res = await fetch(`https://api.oluwasetemi.dev/posts/${id}`)

if (res.status === 404) {
  throw new Error('Post not found') 
}

if (!res.ok) {
  throw new Error(`Failed to fetch post: ${res.statusText}`)
}

const post = await res.json()

const handleImageError = (e: Event) => {
  const target = e.target as HTMLImageElement
  const fallbackUrl = `https://picsum.photos/seed/${id}/800/400`
  
  if (target.src !== fallbackUrl) {
    target.src = fallbackUrl
  }
}
</script>

<style scoped>
.post-detail-container {
  max-width: 700px; /* Optimal reading width */
  margin: 0 auto;
}

.back-link {
  display: inline-flex;
  align-items: center;
  gap: 8px;
  margin-bottom: 40px;
  color: var(--text-secondary);
  font-size: 0.9rem;
  transition: color 0.2s ease;
}

.back-link:hover {
  color: var(--text-color);
  opacity: 1;
}

.post-header {
  margin-bottom: 40px;
  text-align: center;
}

h1 {
  font-size: 2.5rem;
  line-height: 1.2;
  margin-bottom: 16px;
  letter-spacing: -0.03em;
}

.meta {
  color: var(--text-secondary);
  font-size: 0.95rem;
  font-family: monospace;
}

.separator {
  margin: 0 8px;
  opacity: 0.5;
}

.featured-image img {
  width: 100%;
  height: auto;
  border-radius: 12px;
  margin-bottom: 40px;
  border: 1px solid var(--border-color);
  background-color: var(--hover-bg); /* Placeholder background */
  min-height: 200px; /* Prevent layout shift before load */
  object-fit: cover;
}

.content-body {
  font-size: 1.125rem;
  line-height: 1.8;
  color: var(--text-color);
}

/* Deep selector for v-html content */
:deep(.content-body p) {
  margin-bottom: 1.5em;
}

:deep(.content-body h2) {
  font-size: 1.8rem;
  margin-top: 2em;
  margin-bottom: 0.8em;
  letter-spacing: -0.02em;
}

:deep(.content-body h3) {
  font-size: 1.4rem;
  margin-top: 1.5em;
  margin-bottom: 0.8em;
}

:deep(.content-body ul), :deep(.content-body ol) {
  margin-bottom: 1.5em;
  padding-left: 1.5em;
}

:deep(.content-body li) {
  margin-bottom: 0.5em;
}

:deep(.content-body a) {
  color: var(--accent-color);
  text-decoration: underline;
  text-underline-offset: 4px;
}

:deep(.content-body blockquote) {
  border-left: 3px solid var(--accent-color);
  margin: 2em 0;
  padding-left: 1.5em;
  font-style: italic;
  color: var(--text-secondary);
}

:deep(.content-body pre) {
  background: #111;
  padding: 1.5em;
  border-radius: 8px;
  overflow-x: auto;
  border: 1px solid var(--border-color);
  margin-bottom: 2em;
}
</style>
