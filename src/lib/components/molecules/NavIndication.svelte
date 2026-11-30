<script>
  import { DistrictLinks, Moestuin } from "$lib";

  let { colour } = $props();
</script>

<!-- Navigation links to the other districts. -->
<nav aria-label="Andere stadsdelen" style:--district-colour={colour}>
  <DistrictLinks />
  <img alt="moestuin tekening" src={Moestuin} width="150" height="150" />
</nav>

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
