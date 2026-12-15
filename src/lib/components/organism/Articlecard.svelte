
<script>
  import Image from '$lib/components/atoms/Imagearticle.svelte';
  import CardContent from '$lib/components/molecules/CardContent.svelte';

  let { src, alt, stadsdeel, title, href, intro } = $props();
</script>

<article class="article-card">
  <Image {src} {alt} />
  <CardContent {stadsdeel} {title} {href} {intro} />
</article>

<style>
  .article-card {
    position: relative;
    isolation: isolate;
    display: flex;
    flex-direction: column;
    max-inline-size: 22rem;
    overflow: clip;
    border-radius: 1.5rem;
    background-color: var(--color-white);
    color: var(--color-navy);

    /* Hele kaart klikbaar, dus focus zichtbaar op de kaart */
    &:focus-within {
      outline: 2px solid var(--color-orange);
      outline-offset: 3px;
    }
  }

  /* CardTitle is een los component, dus :global() om de <a> erin te stylen */
  .article-card:hover :global(.card-title a) {
    text-decoration: underline;
    text-decoration-color: var(--color-orange);
    text-decoration-thickness: 2px;
    text-underline-offset: 0.3em;
  }
</style>
