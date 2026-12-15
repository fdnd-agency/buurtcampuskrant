
<script>
  let { children } = $props();
</script>

<p class="tag">{@render children()}</p>

<style>
  .tag {
    display: inline-block;
    margin: 0;
    padding: 0.25rem 1rem;
    border-radius: 0.5rem;
    background-color: var(--color-green);
    color: var(--color-white);
    font-size: var(--font-size-small);
    font-weight: 700;
  }
</style>
