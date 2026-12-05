<script>
  import { page } from "$app/state";
  import { StadsdeelIndication } from "$lib";
  import { DISTRICTS } from "$lib/districts";

  // Find the current district using the story slug.
  const district = $derived(
    DISTRICTS.find(
      (d) => d.slug === page.data.story?.district
    )
  );
</script>

{#if district}
  <StadsdeelIndication {district} />
{/if}