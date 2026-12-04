<script>
  let { href, text, classes } = $props();
</script>

<a {href} class={classes}>
  {text}
</a>

<style>
  a {
    border-radius: 24px;
  }
  .btn-large {
    background: orange;
    padding: 1em;
    font-size: 1.3em;
  }

  .btn-pill {
    color: var(--color-white); /* normal: white text */
    font-weight: bolder;
    border: 1px solid var(--color-white);
    padding: var(--xs) var(--s);
    transition:
      background 0.2s,
      color 0.2s;
  }

  .btn-pill:hover,
  .btn-pill:focus-visible {
    background: var(--color-white); /* hover: white background */
    color: var(--button-colour); /* hover: district colour text */
  }
</style>
