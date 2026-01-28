<template>
  <div class="home">
    <header class="page-header">
      <div class="header-content">
        <div>
          <h1>Writing</h1>
          <p class="subtitle">Thoughts, ideas, and experiments.</p>
        </div>
        <div class="view-toggle">
          <button 
            @click="viewMode = 'list'" 
            :class="{ active: viewMode === 'list' }"
            aria-label="List view"
            title="List view"
          >
            <svg xmlns="http://www.w3.org/2000/svg" width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><line x1="8" y1="6" x2="21" y2="6"></line><line x1="8" y1="12" x2="21" y2="12"></line><line x1="8" y1="18" x2="21" y2="18"></line><line x1="3" y1="6" x2="3.01" y2="6"></line><line x1="3" y1="12" x2="3.01" y2="12"></line><line x1="3" y1="18" x2="3.01" y2="18"></line></svg>
          </button>
          <button 
            @click="viewMode = 'grid'" 
            :class="{ active: viewMode === 'grid' }"
            aria-label="Grid view"
            title="Grid view"
          >
            <svg xmlns="http://www.w3.org/2000/svg" width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><rect x="3" y="3" width="7" height="7"></rect><rect x="14" y="3" width="7" height="7"></rect><rect x="14" y="14" width="7" height="7"></rect><rect x="3" y="14" width="7" height="7"></rect></svg>
          </button>
        </div>
      </div>
    </header>

    <div v-if="posts.length" :class="['posts-container', viewMode]">
      <article v-for="post in posts" :key="post.id" class="post-item">
        <RouterLink :to="{ name: 'post-detail', params: { id: post.id } }" class="post-link">
          <div v-if="viewMode === 'grid'" class="post-image">
            <img 
              :src="post.featuredImage || `https://picsum.photos/seed/${post.id}/800/400`" 
              :alt="post.title" 
              loading="lazy"
              @error="handleImageError($event, post.id)" 
            />
          </div>
          <div class="post-meta">
            <time v-if="post.publishedAt">{{ new Date(post.publishedAt).toLocaleDateString(undefined, { year: 'numeric', month: 'short', day: 'numeric' }) }}</time>
            <span v-else>Draft</span>
          </div>
          <div class="post-content">
            <h2>{{ post.title }}</h2>
            <p class="excerpt">{{ post.excerpt || (post.content ? post.content.replace(/<[^>]*>?/gm, '').substring(0, 140) + '...' : '') }}</p>
          </div>
        </RouterLink>
      </article>
    </div>
    <div v-else class="empty-state">
      <p>No posts found.</p>
    </div>
  </div>
</template>

<script setup lang="ts">
import { ref } from 'vue'

// Top-level await for Suspense
const res = await fetch('https://api.oluwasetemi.dev/posts')

if (!res.ok) {
  throw new Error('Failed to fetch posts')
}

const data = await res.json()
// Handle response structure { data: [...], meta: ... }
const posts = data.data || []

const viewMode = ref<'list' | 'grid'>('list')

const handleImageError = (e: Event, id: number | string) => {
  const target = e.target as HTMLImageElement
  const fallbackUrl = `https://picsum.photos/seed/${id}/800/400`
  
  if (target.src !== fallbackUrl) {
    target.src = fallbackUrl
  }
}
</script>

<style scoped>
.home {
  padding-top: 20px;
}

.page-header {
  margin-bottom: 60px;
}

.header-content {
  display: flex;
  justify-content: space-between;
  align-items: flex-end;
}

h1 {
  font-size: 2.5rem;
  letter-spacing: -0.04em;
  margin-bottom: 10px;
}

.subtitle {
  color: var(--text-secondary);
  font-size: 1.1rem;
}

.view-toggle {
  display: flex;
  background: var(--hover-bg);
  padding: 4px;
  border-radius: 8px;
  gap: 2px;
}

.view-toggle button {
  background: transparent;
  padding: 6px;
  border-radius: 6px;
  color: var(--text-secondary);
  display: flex;
  align-items: center;
  justify-content: center;
  transition: all 0.2s ease;
}

.view-toggle button:hover {
  color: var(--text-color);
  opacity: 1;
}

.view-toggle button.active {
  background: var(--bg-color);
  color: var(--text-color);
  box-shadow: 0 1px 3px rgba(0,0,0,0.1);
}

/* List View Styles */
.posts-container.list {
  display: flex;
  flex-direction: column;
  gap: 32px;
}

.posts-container.list .post-item {
  transition: transform 0.2s ease;
}

.posts-container.list .post-link {
  display: flex;
  flex-direction: column;
  text-decoration: none;
  gap: 8px;
  opacity: 1; 
}

.posts-container.list .post-link:hover h2 {
  color: var(--accent-color);
  text-decoration: underline;
  text-underline-offset: 4px;
}

.posts-container.list .post-meta {
  font-size: 0.85rem;
  color: var(--text-secondary);
  font-family: monospace;
}

.posts-container.list .post-content h2 {
  font-size: 1.5rem;
  margin: 0 0 8px 0;
  color: var(--text-color);
  letter-spacing: -0.02em;
}

.posts-container.list .excerpt {
  color: var(--text-secondary);
  margin: 0;
  font-size: 1rem;
  line-height: 1.6;
}

/* Grid View Styles */
.posts-container.grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(280px, 1fr));
  gap: 32px;
}

.posts-container.grid .post-item {
  border: 1px solid var(--border-color);
  border-radius: 12px;
  overflow: hidden;
  transition: transform 0.2s ease, border-color 0.2s ease;
  height: 100%;
}

.posts-container.grid .post-item:hover {
  transform: translateY(-4px);
  border-color: var(--text-secondary);
}

.posts-container.grid .post-link {
  display: flex;
  flex-direction: column;
  height: 100%;
  text-decoration: none;
}

.posts-container.grid .post-image {
  aspect-ratio: 16/9;
  overflow: hidden;
  background-color: var(--hover-bg);
}

.posts-container.grid .post-image img {
  width: 100%;
  height: 100%;
  object-fit: cover;
  transition: transform 0.3s ease;
}

.posts-container.grid .post-item:hover .post-image img {
  transform: scale(1.05);
}

.posts-container.grid .post-meta {
  padding: 16px 20px 0;
  font-size: 0.8rem;
  color: var(--text-secondary);
  font-family: monospace;
}

.posts-container.grid .post-content {
  padding: 12px 20px 24px;
  flex: 1;
  display: flex;
  flex-direction: column;
}

.posts-container.grid .post-content h2 {
  font-size: 1.25rem;
  margin: 0 0 12px 0;
  color: var(--text-color);
  line-height: 1.3;
}

.posts-container.grid .excerpt {
  color: var(--text-secondary);
  font-size: 0.95rem;
  line-height: 1.5;
  display: -webkit-box;
  -webkit-line-clamp: 3;
  -webkit-box-orient: vertical;
  overflow: hidden;
}

@media (min-width: 640px) {
  /* List View Responsive */
  .posts-container.list .post-link {
    flex-direction: row;
    align-items: baseline;
    gap: 32px;
  }
  
  .posts-container.list .post-meta {
    flex-shrink: 0;
    width: 120px;
    text-align: right;
  }
}
</style>
