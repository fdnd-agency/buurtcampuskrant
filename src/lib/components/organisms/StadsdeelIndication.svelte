<script>
  import { HeaderIndication, NavIndication } from "$lib";

  let { district } = $props();
</script>

<!-- Use the district colour as the section background. -->
<section style:background="{district.colour}" style:--button-colour="{district.colour}">
  <HeaderIndication
    name={district.name}
    slug={district.slug}
  />
  <NavIndication name={district.name}
    slug={district.slug} color={district.colour} />
</section>

<style>
  section {
    margin: 0;
    padding: var(--spacing-s) var(--spacing-m);
    color: var(--color-white);
    height: fit-content;
    width: auto;
    font-family: 'Arial', Futura, "Century Gothic", sans-serif;

    @media (min-width: 768px) {
        display: flex;
        align-items: center;
        justify-content: space-between;
    }
  }
</style>