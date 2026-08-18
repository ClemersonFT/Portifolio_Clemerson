<script setup lang="ts">
const groups = [
  {
    title: 'Front-end',
    items: ['Vue 3', 'TypeScript', 'Quasar', 'HTML/CSS', 'JavaScript'],
  },
  {
    title: 'Back-end',
    items: ['Java', 'Spring Boot', 'Spring Security', 'JWT', 'PHP (MVC)', 'Hibernate/JPA'],
  },
  {
    title: 'Dados & infra',
    items: ['MySQL', 'Docker', 'Git/GitHub'],
  },
]
</script>

<template>
  <section id="skills">
    <div class="container">
      <p class="eyebrow">Skills</p>
      <h2>Ferramentas que uso no dia a dia.</h2>

      <div class="groups">
        <div v-for="g in groups" :key="g.title" class="group">
          <h3>{{ g.title }}</h3>
          <ul>
            <li v-for="i in g.items" :key="i">{{ i }}</li>
          </ul>
        </div>
      </div>
    </div>
  </section>
</template>

<style scoped>
h2 {
  font-size: clamp(1.6rem, 3vw, 2.1rem);
  margin: 16px 0 40px;
}

.groups {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 32px;
}

.group h3 {
  font-family: var(--font-mono);
  font-size: 0.85rem;
  text-transform: uppercase;
  letter-spacing: 0.05em;
  color: var(--accent);
  margin-bottom: 16px;
  font-weight: 500;
}

.group ul {
  list-style: none;
  padding: 0;
  margin: 0;
  display: flex;
  flex-direction: column;
  gap: 10px;
}

.group li {
  font-size: 0.95rem;
  color: var(--text);
  padding-bottom: 10px;
  border-bottom: 1px solid var(--border);
}

@media (max-width: 780px) {
  .groups {
    grid-template-columns: 1fr;
    gap: 28px;
  }
}
</style>
