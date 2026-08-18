<script setup lang="ts">
const facts = [
  { k: '6º', v: 'semestre — Eng. de Software, Univille' },
  { k: '3', v: 'linguagens no dia a dia: Java, TypeScript, PHP' },
  { k: '1', v: 'projeto em produção com equipe: Libranos' },
]
</script>

<template>
  <section id="sobre">
    <div class="container about-inner">
      <div>
        <p class="eyebrow">Sobre</p>
        <h2>Gosto de entender o sistema de ponta a ponta.</h2>
        <p class="body-text">
          Trabalho tanto em projetos de equipe quanto em entregas individuais
          de faculdade, sempre tentando entender a arquitetura por trás do
          código — camada lógica e física, onde cada responsabilidade mora e
          por quê. Curto ferramentas que resolvem um problema real: já
          construí desde um sistema de chamada acadêmica em PHP até um
          gerenciador de e-mail em Java que faz limpeza automática de caixa
          de entrada.
        </p>
        <p class="body-text">
          Fora do código, gosto de acompanhar tecnologia, jogar e aprender coisas novas. 
          No fim, boa parte do que faço tem a mesma lógica: entender o problema, descobrir como resolver e ir melhorando no processo.
        </p>
      </div>
      <ul class="facts">
        <li v-for="f in facts" :key="f.v">
          <span class="fact-k">{{ f.k }}</span>
          <span class="fact-v">{{ f.v }}</span>
        </li>
      </ul>
    </div>
  </section>
</template>

<style scoped>
.about-inner {
  display: grid;
  grid-template-columns: 1.3fr 0.7fr;
  gap: 56px;
}

h2 {
  font-size: clamp(1.6rem, 3vw, 2.1rem);
  margin: 16px 0 24px;
  max-width: 22ch;
}

.body-text {
  color: var(--text-dim);
  max-width: 56ch;
}

.facts {
  list-style: none;
  margin: 0;
  padding: 0;
  display: flex;
  flex-direction: column;
  gap: 24px;
}

.facts li {
  border-left: 2px solid var(--accent-dim);
  padding-left: 16px;
}

.fact-k {
  display: block;
  font-family: var(--font-display);
  font-size: 1.8rem;
  color: var(--accent);
}

.fact-v {
  display: block;
  color: var(--text-dim);
  font-size: 0.9rem;
  margin-top: 4px;
}

@media (max-width: 780px) {
  .about-inner {
    grid-template-columns: 1fr;
  }
}
</style>
