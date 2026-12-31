<script>
  import { Button } from "$lib";
  import { DISTRICTS } from "$lib/districts";

  let { slug, title } = $props();

  // Find the district that matches the slug, so the breadcrumb
  // can show its name and colour from DISTRICTS.
  let district = $derived(DISTRICTS.find((item) => item.slug === slug));
</script>

<nav aria-label="Pagina Positie">
  <ol>
    <li><Button href="/" text="Home" classes="btn-bread-crumb home" /></li>
    <li style="--district-colour: {district.colour}">
      <Button href="/{slug}" text={district.name} classes="btn-bread-crumb district" />
    </li>
    <li aria-current="page">{title}</li>
  </ol>
</nav>

<style> 
  nav {
    height: fit-content;
    padding: var(--spacing-s) var(--spacing-m);
    font-family: 'ArialBold', "Century Gothic", sans-serif;
    font-size: var(--font-size-p);

    ol {
      display: flex;
      flex-direction: row;
      align-items: baseline;
      gap: 0.5rem;
      list-style: none;
      padding: 0;
    }

    li {
      white-space: nowrap;
    }

    li[aria-current="page"] {
      min-width: 0; /* allows the BreadCrumb to shrink */
      overflow: hidden;
      text-overflow: ellipsis;
    }

    li + li::before { 
      content: "/"; 
      content: "/" / ""; /* empty alternative text: not read aloud */
      margin-right: 0.5rem;
      color: var(--color-navy-light);
    }

    li :global(.home) {
      color: var(--color-navy);
      font-family: 'Arial', "Century Gothic", sans-serif;
    }

    li :global(.district) {
      color: var(--district-colour);
    }

    li:nth-of-type(3) {
      color: var(--color-navy-dark);
    }
  }
</style>