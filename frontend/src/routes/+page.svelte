<script lang="ts">
  import Canvas from '$lib/components/Canvas.svelte';
</script>

<div class="page">
  <header class="page__header">
    <h1>Mind Map AI</h1>
    <p>Double-click anywhere to add a node. Drag nodes to rearrange.</p>
  </header>

  <section class="page__canvas">
    <Canvas />
  </section>
</div>

<style>
  .page {
    display: flex;
    flex-direction: column;
    height: 100vh;
    font-family: system-ui, -apple-system, BlinkMacSystemFont, "Segoe UI", sans-serif;
  }

  .page__header {
    padding: 1.5rem 2rem;
    background: #0f172a;
    color: #f8fafc;
    box-shadow: 0 2px 6px rgba(15, 23, 42, 0.2);
    z-index: 1;
  }

  .page__header h1 {
    margin: 0;
    font-size: 1.75rem;
    line-height: 1.2;
  }

  .page__header p {
    margin: 0.5rem 0 0;
    font-size: 0.95rem;
    opacity: 0.85;
  }

  .page__canvas {
    flex: 1;
    min-height: 0;
    position: relative;
  }
</style>
