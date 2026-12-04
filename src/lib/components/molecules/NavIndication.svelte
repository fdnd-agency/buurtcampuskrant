<script>
  import { Moestuin } from "$lib";
  import { DISTRICTS } from "$lib/districts";
  import { Button } from "$lib";
  
  let { name, slug } = $props();
</script>

<div class="district-navigation">
  <!-- Navigation links to the other districts. -->
  <nav
    class="district-menu"
    aria-label="andere-stadsdelen"
  >
    {#each DISTRICTS as district}
        <Button href="/{district.slug}" text={district.name} classes="btn-pill"></Button>
    {/each}
    <img alt="moestuin tekening" src={Moestuin} width="150" height="150" />
  </nav>
</div>

<style>
  nav {
    display: flex;
    flex-direction: row;
    align-items: center;
    align-self: flex-end;
    gap: var(--s);
    width: fit-content;
    height: fit-content;
    img {
      margin: var(--xs) 0;
    }
  }
</style>
