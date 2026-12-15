
<script>
  let { children } = $props();
</script>

<p class="intro">{@render children()}</p>

<style>
  .intro {
    margin: 0;
    font-size: var(--font-size-small);
    line-height: 1.4;

    @container page (min-width: 60rem) {
      font-size: var(--font-size-normal);
    }
  }
</style>
