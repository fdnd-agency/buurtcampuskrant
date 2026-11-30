<script>
  import { DISTRICTS } from "$lib/districts";
</script>

{#each DISTRICTS as district}
  <a href="/{district.slug}">
    {district.name}
  </a>
{/each}

<style>
  a {
    color: var(--color-white);
    font-weight: bolder;
    border: 1px solid var(--color-white);
    border-radius: 24px;
    padding: var(--xs) var(--s);

    /* Smoothly animate the pill's hover effects. */
    transition:
      background-color 300ms ease-in-out,
      color 300ms ease-in-out,
      transform 300ms ease-in-out;
    &:hover {
      background-color: var(--color-white);
      color: var(--district-colour);
      transform: translateY(-5px);
    }

    /* Keep keyboard navigation visually accessible. */
    &:focus-visible {
      background-color: var(--color-white);
      color: var(--district-colour);
      outline-offset: 4px;
    }
  }
</style>

