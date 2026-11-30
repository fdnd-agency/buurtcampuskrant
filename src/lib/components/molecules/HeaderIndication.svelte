<script>
  import { DistrictIndication, DistrictArticlesLink } from "$lib";

  let { name, slug } = $props();
</script>

<header>
  <DistrictIndication {name} />
  <DistrictArticlesLink {name} {slug} />
</header>

<style>
  header {
    display: flex;
    flex-direction: column;
    align-items: start;
    justify-content: center;
    text-align: center;
    width: fit-content;
    height: fit-content;
  }
</style>
