<script>
  import { Button } from "$lib";

  let { name, slug, title } = $props();
</script>

<nav aria-label="Breadcrumb"> <!-- "Pagina Positie" als aria label naam?-->
  <ol>
    <li><Button href="/" text="Home" classes="btn-bread-crumb" /></li>
    <li><Button href="/{slug}" text={name} classes="btn-bread-crumb" /></li>
    <li aria-current="page">{title}</li>
  </ol>
</nav>

<style> 
  nav {
    width: max-content;
    height: fit-content;
    padding: var(--spacing-s) var(--spacing-m);
    font-family: 'ArialBold', "Century Gothic", sans-serif;
    font-size: var(--font-size-p);
    font-weight: 700;

    ol {
      display: flex;
      flex-direction: row;
      gap: 0.5rem;
      list-style: none;
      padding: 0;
    }

    li + li::before { 
      content: "/"; 
      margin-right: 0.5rem;
    }
  }
</style>