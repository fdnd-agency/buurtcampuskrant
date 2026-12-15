<script>
  import Articlecard from '$lib/components/organism/Articlecard.svelte';
</script>

<section class="krant" aria-labelledby="krant-title">
  <h2 id="krant-title">Uit de krant</h2>

  <article class="cards">
<!-- Temporary mockup data -->
    <Articlecard
      src="https://placehold.co/600x338"
      alt="Drie buurtbewoners lachen samen op straat"
      stadsdeel="Oost"
      title="Een groenere buurt begint bij de buren"
      intro="Een groenere buurt begint bij de buren een groenere buurt begint bij de buren een groenere buurt."
      level={3}
    />
  </article>
</section>

<style>
  .krant {
    padding: 2rem 1rem;
    background-color: var(--color-sand);
    color: var(--color-navy);

    @container page (min-width: 60rem) {
      padding: 3rem 4rem 5rem;
    }
  }

  h2 {
    margin: 0 0 2rem;
    font-size: clamp(2.5rem, 6vw, 4rem);
    font-weight: 800;
    line-height: 1;

    @container page (min-width: 60rem) {
      margin-block-end: 4rem;
    }
  }

  .cards {
    display: grid;
    justify-items: center;

    @container page (min-width: 60rem) {
      grid-template-columns: 18.5rem;
      justify-content: center;
    }
  }
</style>