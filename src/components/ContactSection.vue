<script setup lang="ts">
const contacts = [
  { label: 'E-mail', value: 'Clemersonfreislebentroian@gmail.com', href: 'mailto:Clemersonfreislebentroian@gmail.com' },
  { label: 'GitHub', value: 'github.com/ClemersonFT', href: 'https://github.com/ClemersonFT' },
  { label: 'LinkedIn', value: 'linkedin.com/in/clemersonft', href: 'https://linkedin.com/in/clemersonft' },
]
</script>

<template>
  <section id="contato" class="contact">
    <div class="container">
      <p class="eyebrow">Contato</p>
      <h2>Bora conversar?</h2>
      <p class="lede">
        Aberto a estágio e projetos. Manda uma mensagem por qualquer um
        dos canais abaixo.
      </p>

      <ul class="channels">
        <li v-for="c in contacts" :key="c.label">
          <a :href="c.href" target="_blank" rel="noopener">
            <span class="label">{{ c.label }}</span>
            <span class="value">{{ c.value }}</span>
          </a>
        </li>
      </ul>
    </div>
  </section>
</template>

<style scoped>
.contact {
  border-bottom: none;
}

h2 {
  font-size: clamp(1.8rem, 4vw, 2.6rem);
  margin: 16px 0 12px;
}

.lede {
  color: var(--text-dim);
  max-width: 46ch;
  margin-bottom: 40px;
}

.channels {
  list-style: none;
  margin: 0;
  padding: 0;
  display: flex;
  flex-direction: column;
}

.channels a {
  display: flex;
  align-items: baseline;
  justify-content: space-between;
  text-decoration: none;
  padding: 20px 0;
  border-top: 1px solid var(--border);
  transition: padding-left 0.2s ease;
}

.channels li:last-child a {
  border-bottom: 1px solid var(--border);
}

.channels a:hover {
  padding-left: 8px;
  color: var(--accent);
}

.label {
  font-family: var(--font-mono);
  font-size: 0.8rem;
  color: var(--text-faint);
}

.value {
  font-family: var(--font-display);
  font-size: 1.15rem;
}
</style>
