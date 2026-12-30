<script>
  import { StadsdeelIndication } from "$lib";
  import { DISTRICTS } from "$lib/districts";

  let { data } = $props();

  // Find the current district using the story slug.
  const district = DISTRICTS.find(
    (d) => d.slug === data.story.district
  );
</script>

{#if district}
  <StadsdeelIndication {district} />
{/if}

<h1>{data.story.title}</h1>
<p>{data.story.intro}</p>