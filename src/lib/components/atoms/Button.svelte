<script>
  let {
		href,
		text,
		classes
	} = $props()
</script>

  <a {href} class="{classes}">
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
      color: var(--button-colour);
      font-weight: bolder;
      border: 1px solid var(--color-white);
      padding: var(--xs) var(--s);
    }
</style>
