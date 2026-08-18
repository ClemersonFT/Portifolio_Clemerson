<script setup lang="ts">
</script>

<template>
  <section id="top" class="hero">
    <div class="container hero-inner">
      <div class="hero-text">
        <p class="eyebrow">Disponível para estágio</p>
        <h1>
          Clemerson<br />
          <span class="accent-text">Desenvolvedor em formação.</span>
        </h1>
        <p class="lede">
          Estudante de Engenharia de Software na Univille, 
          com foco em desenvolvimento full-stack. Trabalho com Vue,
          TypeScript, Java, Spring Boot, SQL e Docker, buscando transformar ideias em aplicações funcionais.
        </p>
        <div class="hero-actions">
          <a href="#projetos" class="btn-primary">Ver projetos</a>
          <a href="#contato" class="btn-ghost">Falar comigo</a>
        </div>
      </div>

      <div class="hero-diagram" aria-hidden="true">
        <svg viewBox="0 0 360 320" xmlns="http://www.w3.org/2000/svg">
          <line x1="180" y1="70" x2="90" y2="170" class="edge" />
          <line x1="180" y1="70" x2="270" y2="170" class="edge" />
          <line x1="90" y1="170" x2="180" y2="260" class="edge" />
          <line x1="270" y1="170" x2="180" y2="260" class="edge" />
          <line x1="90" y1="170" x2="270" y2="170" class="edge edge-dim" />

          <line x1="180" y1="70" x2="90" y2="170" class="pulse" />
          <line x1="270" y1="170" x2="180" y2="260" class="pulse pulse-delay" />

          <g class="node">
            <circle cx="180" cy="70" r="26" />
            <text x="180" y="75" text-anchor="middle">Vue</text>
          </g>
          <g class="node node-alt">
            <circle cx="90" cy="170" r="26" />
            <text x="90" y="175" text-anchor="middle">API</text>
          </g>
          <g class="node node-alt">
            <circle cx="270" cy="170" r="26" />
            <text x="270" y="175" text-anchor="middle">Auth</text>
          </g>
          <g class="node">
            <circle cx="180" cy="260" r="26" />
            <text x="180" y="265" text-anchor="middle">SQL</text>
          </g>
        </svg>
      </div>
    </div>
  </section>
</template>

<style scoped>
.hero {
  padding-top: 96px;
  border-bottom: 1px solid var(--border);
}

.hero-inner {
  display: grid;
  grid-template-columns: 1.1fr 0.9fr;
  gap: 48px;
  align-items: center;
}

.hero-text h1 {
  font-size: clamp(2.2rem, 5vw, 3.4rem);
  line-height: 1.08;
  margin: 20px 0 24px;
}

.accent-text {
  color: var(--accent);
}

.lede {
  color: var(--text-dim);
  max-width: 44ch;
  font-size: 1.05rem;
}

.hero-actions {
  display: flex;
  gap: 14px;
  margin-top: 32px;
}

.btn-primary,
.btn-ghost {
  font-family: var(--font-mono);
  font-size: 0.85rem;
  text-decoration: none;
  padding: 12px 22px;
  border-radius: var(--radius);
  transition: transform 0.15s ease, background 0.15s ease, border-color 0.15s ease;
}

.btn-primary {
  background: var(--accent);
  color: #06120f;
  font-weight: 500;
}

.btn-primary:hover {
  transform: translateY(-2px);
}

.btn-ghost {
  border: 1px solid var(--border);
  color: var(--text);
}

.btn-ghost:hover {
  border-color: var(--accent-dim);
}

.hero-diagram svg {
  width: 100%;
  height: auto;
}

.edge {
  stroke: var(--border);
  stroke-width: 1.5;
}

.edge-dim {
  stroke: var(--border);
  opacity: 0.5;
}

.pulse {
  stroke: var(--accent);
  stroke-width: 2;
  stroke-dasharray: 8 220;
  animation: flow 3.2s linear infinite;
}

.pulse-delay {
  animation-delay: 1.6s;
}

@keyframes flow {
  from {
    stroke-dashoffset: 0;
  }
  to {
    stroke-dashoffset: -228;
  }
}

.node circle {
  fill: var(--bg-elevated-2);
  stroke: var(--accent);
  stroke-width: 1.5;
}

.node-alt circle {
  stroke: var(--accent-warm);
}

.node text {
  fill: var(--text);
  font-family: var(--font-mono);
  font-size: 13px;
}

@media (prefers-reduced-motion: reduce) {
  .pulse {
    animation: none;
    stroke-dasharray: none;
  }
}

@media (max-width: 860px) {
  .hero-inner {
    grid-template-columns: 1fr;
  }
  .hero-diagram {
    max-width: 320px;
    margin: 0 auto;
  }
}
</style>
