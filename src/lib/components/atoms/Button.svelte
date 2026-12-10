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
    padding: var(--spacing-s);
    font-size: 1.3em;
  }

  .btn-pill {
    color: var(--color-white); /* normal: white text */
    font-weight: bolder;
    border: 1px solid var(--color-white);
    padding: var(--spacing-xs) var(--spacing-s);
    transition:
      background 0.2s,
      color 0.2s;

    &:hover {
      background: var(--color-white); /* hover: white background */
      color: var(--button-colour); /* hover: district colour text */
    }
    &:focus-visible {
      outline: 3px solid orange;
      outline-offset: 3px;
    }
  }
</style>
