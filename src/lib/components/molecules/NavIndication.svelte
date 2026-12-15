<script>
  import { Moestuin } from "$lib";
  import { DISTRICTS } from "$lib/districts";
  import { Button } from "$lib";

  let { name, slug } = $props();
</script>

<!-- <svelte:head>
  <link rel="preload" as="image" href={Moestuin} fetchpriority="high" />
</svelte:head> -->

<div class="district-navigation">
  <!-- Navigation links to the other districts. -->
  <nav class="district-menu" aria-label="Andere stadsdelen">
    {#each DISTRICTS as district}
      <Button href="/{district.slug}" text={district.name} classes="btn-pill"></Button>
    {/each}
    <img src={Moestuin} width="150" height="150" alt="moestuin tekening" fetchpriority="high" />
  </nav>
</div>

<style>
  nav {
    display: flex;
    flex-wrap: wrap; /* pills move to the next line if there's no room */
    align-items: center;
    gap: var(--spacing-s);
    width: fit-content;
    height: fit-content;
    margin-top: var(--spacing-s); /* space between header and nav when stacked */

    img {
      margin: var(--spacing-xs) 0;
      width: clamp(80px, 20vw, 150px);
      height: auto;
      display: block;
    }

    @media (min-width: 768px) {
      flex-wrap: nowrap;
      align-self: flex-end; /* only needed when the section is a row */
      margin-top: 0;
    }
  }
</style>
