<script>
  import { Button } from "$lib";

  let { name, slug, title } = $props();
</script>

<nav aria-label="Breadcrumb">
  <Button href="/" text="Home" classes="btn-bread-crumb" /> /
  <Button href="/{slug}" text={name} classes="btn-bread-crumb" /> /
  <span aria-current="page">{title}</span>
</nav>

<style> 
  nav {
    width: max-content;
    height: fit-content;
    padding: var(--spacing-s) var(--spacing-m);
    font-family: 'ArialBold', "Century Gothic", sans-serif;
    font-size: var(--font-size-p);
    font-weight: 700;
  }
</style>