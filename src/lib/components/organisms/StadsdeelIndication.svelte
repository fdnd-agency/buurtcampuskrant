<script>
  import { HeaderIndication, NavIndication } from "$lib";

  let { district } = $props();
</script>

<!-- Use the district colour as the section background. -->
<!-- Apply the district colour to the background. -->
<section style:background-color={district.colour}>
  <HeaderIndication
    name={district.name}
    slug={district.slug}
  />
  <NavIndication color={district.colour}/>
</section>

<style>
  section {
    margin: 0;
    padding: var(--s) var(--m);
    color: var(--color-white);
    display: flex;
    align-items: center;
    height: fit-content;
    width: auto;
    justify-content: space-between;
    font-family: Futura, "Century Gothic", sans-serif;
  }
</style>