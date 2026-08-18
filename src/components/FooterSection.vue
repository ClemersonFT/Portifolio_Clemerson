<script setup lang="ts">
const year = new Date().getFullYear()
</script>

<template>
  <footer class="footer">
    <div class="container footer-inner">
      <span>© {{ year }} Clemerson</span>
      <span>Construído com Vue 3 + TypeScript</span>
    </div>
  </footer>
</template>

<style scoped>
.footer {
  padding: 32px 0;
}

.footer-inner {
  display: flex;
  justify-content: space-between;
  font-family: var(--font-mono);
  font-size: 0.78rem;
  color: var(--text-faint);
}

@media (max-width: 560px) {
  .footer-inner {
    flex-direction: column;
    gap: 6px;
  }
}
</style>
