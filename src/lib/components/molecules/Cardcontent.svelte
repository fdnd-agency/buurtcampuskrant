
<script>
  import Tag from '$lib/components/atoms/Tag.svelte';
  import CardTitle from '$lib/components/atoms/Cardtitle.svelte';
  import Intro from '$lib/components/atoms/Intro.svelte';

  let { stadsdeel, title, href, intro } = $props();
</script>

<section class="content">
  <Tag>{stadsdeel}</Tag>
  <CardTitle {href}>{title}</CardTitle>
  <Intro>{intro}</Intro>
</section>

<style>
  .content {
    flex: 1;
    margin-block-start: -1.5rem;
    padding: 1rem 1rem 2rem;
    border-radius: 1.5rem 1.5rem 0 0;
    background-color: var(--color-white);

    @container page (min-width: 60rem) {
      padding: 1.25rem 1.25rem 2.5rem;
    }
  }
</style>
