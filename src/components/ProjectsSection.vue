<script setup lang="ts">
interface Project {
  name: string
  tag: string
  description: string
  stack: string[]
  href?: string
}

const projects: Project[] = [
  {
    name: 'Libranos',
    tag: 'Projeto em equipe',
    description:
      'Plataforma de aprendizado de Libras. Liderei a refatoração do front-end — quebrando um componente Vue monolítico em composables e sub-componentes — e construí o sistema de progresso do aluno, com persistência local e uma tela de visão geral ("Meu Progresso"). Também mexi na correção de cascatas no back-end e revisão de testes.',
    stack: ['Vue 3', 'TypeScript', 'Quasar', 'Spring Boot', 'JWT', 'MySQL', 'Docker'],
    href: 'https://github.com/Libranos',
  },
  {
    name: 'MailManager',
    tag: 'Projeto pessoal',
    description:
      'Ferramenta desktop em Java para limpeza automatizada de caixa de e-mail via IMAP: processamento em lote, análise dos remetentes que mais lotam a caixa, lista de bloqueio por palavra-chave e criptografia de credenciais com AES-CBC + PBKDF2. Empacotada como JAR executável.',
    stack: ['Java', 'Spring Boot', 'IMAP', 'AES-CBC'],
    href: "https://github.com/ClemersonFT/Mail_Manager",
  },
  {
    name: 'AtendeLab',
    tag: 'Projeto acadêmico',
    description:
      'Sistema de controle de presença construído do zero em PHP MVC para a disciplina de Fábrica de Software: modelagem do banco, autenticação com middleware de sessão e integração completa com o front-end.',
    stack: ['PHP', 'MVC', 'MySQL'],
    href: 'https://github.com/ClemersonFT/Atendelab',
  },
]
</script>

<template>
  <section id="projetos">
    <div class="container">
      <p class="eyebrow">Projetos</p>
      <h2>O que eu construí até aqui.</h2>

      <div class="grid">
        <article v-for="p in projects" :key="p.name" class="card">
          <div class="card-head">
            <h3>{{ p.name }}</h3>
            <span class="tag">{{ p.tag }}</span>
          </div>
          <p class="desc">{{ p.description }}</p>
          <ul class="stack">
            <li v-for="s in p.stack" :key="s">{{ s }}</li>
          </ul>
          <a v-if="p.href" :href="p.href" target="_blank" rel="noopener" class="card-link">
            Ver repositório →
          </a>
        </article>
      </div>
    </div>
  </section>
</template>

<style scoped>
h2 {
  font-size: clamp(1.6rem, 3vw, 2.1rem);
  margin: 16px 0 40px;
}

.grid {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 20px;
}

.card {
  background: var(--bg-elevated);
  border: 1px solid var(--border);
  border-radius: var(--radius);
  padding: 28px;
  display: flex;
  flex-direction: column;
  transition: border-color 0.2s ease, transform 0.2s ease;
}

.card:hover {
  border-color: var(--accent-dim);
  transform: translateY(-3px);
}

.card-head {
  display: flex;
  align-items: baseline;
  justify-content: space-between;
  gap: 8px;
  margin-bottom: 12px;
}

.card-head h3 {
  font-size: 1.2rem;
}

.tag {
  font-family: var(--font-mono);
  font-size: 0.7rem;
  color: var(--accent-warm);
  white-space: nowrap;
}

.desc {
  color: var(--text-dim);
  font-size: 0.92rem;
  flex-grow: 1;
}

.stack {
  list-style: none;
  padding: 0;
  margin: 16px 0 0;
  display: flex;
  flex-wrap: wrap;
  gap: 6px;
}

.stack li {
  font-family: var(--font-mono);
  font-size: 0.72rem;
  color: var(--text-dim);
  border: 1px solid var(--border);
  border-radius: 4px;
  padding: 3px 8px;
}

.card-link {
  margin-top: 20px;
  font-size: 0.85rem;
  color: var(--accent);
  text-decoration: none;
}

.card-link:hover {
  text-decoration: underline;
}

@media (max-width: 900px) {
  .grid {
    grid-template-columns: 1fr;
  }
}
</style>
