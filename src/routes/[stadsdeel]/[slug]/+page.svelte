<script>
  import { StadsdeelIndication, BreadCrumb } from "$lib";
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
<BreadCrumb slug={data.story.district} title={data.story.title} colour={district.colour} />

<h1>{data.story.title}</h1>
<p>{data.story.intro}</p>