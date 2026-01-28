<template>
  <div class="not-found">
    <h1>404</h1>
    <p>The page you are looking for does not exist.</p>
    <RouterLink to="/" class="home-link">Go back home</RouterLink>
  </div>
</template>

<style scoped>
.not-found {
  text-align: center;
  padding: 100px 20px;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
}

h1 {
  font-size: 4rem;
  margin-bottom: 16px;
  color: var(--text-color);
}

p {
  color: var(--text-secondary);
  font-size: 1.2rem;
  margin-bottom: 32px;
}

.home-link {
  display: inline-block;
  padding: 10px 20px;
  background-color: var(--accent-color);
  color: var(--bg-color);
  border-radius: 6px;
  font-weight: 500;
  text-decoration: none;
  transition: opacity 0.2s;
}

.home-link:hover {
  opacity: 0.9;
}
</style>
