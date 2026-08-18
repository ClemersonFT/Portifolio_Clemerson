<script setup lang="ts">
const links = [
  { label: 'Sobre', href: '#sobre' },
  { label: 'Projetos', href: '#projetos' },
  { label: 'Skills', href: '#skills' },
  { label: 'Contato', href: '#contato' },
]
</script>

<template>
  <header class="nav">
    <div class="container nav-inner">
      <a href="#top" class="logo">CL<span class="dot">.</span></a>
      <nav class="links">
        <a v-for="l in links" :key="l.href" :href="l.href">{{ l.label }}</a>
      </nav>
    </div>
  </header>
</template>

<style scoped>
.nav {
  position: sticky;
  top: 0;
  z-index: 50;
  background: rgba(14, 16, 19, 0.8);
  backdrop-filter: blur(10px);
  border-bottom: 1px solid var(--border);
}

.nav-inner {
  display: flex;
  align-items: center;
  justify-content: space-between;
  height: 64px;
}

.logo {
  font-family: var(--font-display);
  font-weight: 700;
  font-size: 1.1rem;
  text-decoration: none;
  color: var(--text);
}

.dot {
  color: var(--accent);
}

.links {
  display: flex;
  gap: 28px;
}

.links a {
  text-decoration: none;
  font-size: 0.9rem;
  color: var(--text-dim);
  transition: color 0.2s ease;
}

.links a:hover {
  color: var(--text);
}

@media (max-width: 560px) {
  .links {
    gap: 16px;
  }
  .links a {
    font-size: 0.8rem;
  }
}
</style>
