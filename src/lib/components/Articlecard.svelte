<article class="article-card">
  <img src="https://placehold.co/600x338" alt="Drie buurtbewoners lachen samen op straat" width="600" height="338" loading="lazy" >

  <section class="content">
    <p class="stadsdeel">Oost</p>
    <h2><a href="/oost/een-groenere-buurt">Een groenere buurt begint bij de buren</a></h2>
    <p class="intro">Een groenere buurt begint bij de buren een groenere buurt begint bij de buren een groenere buurt.</p>
  </section>
</article>

<style>
:root{
     --hue-orange: 21;
    --hue-navy: 239;
    --hue-teal: 186;
    --hue-green: 74;

    --color-orange: hsl(var(--hue-orange), 90%, 48%);
    --color-navy: hsl(var(--hue-navy), 34%, 30%);
    --color-teal: hsl(var(--hue-teal), 85%, 21%);
    --color-green: hsl(var(--hue-green), 37%, 47%);
    --color-white: hsl(0, 0%, 100%);
    --color-sand: hsl(var(--hue-orange), 55%, 90%);

    --font-size-h1: 2.5rem;
    --font-size-h2: 2rem;
    --font-size-h3: 1.5rem;
    --font-size-h4: 1.3rem;
    --font-size-large: 1.25rem;
    --font-size-normal: 1.12rem;
    --font-size-small: 1rem;
}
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

    /* Hele kaart klikbaar maakt focus zichtbaar, oranje onderlijn onder de titel*/
    &:focus-within {
      outline: 2px solid var(--color-orange);
      outline-offset: 3px;
    }
  }

  /* ---------- Afbeelding ---------- */
  img {
    /* Onder de inhoud, zodat de witte kaart erover valt */
    position: relative;
    z-index: -1;
    display: block;
    inline-size: 100%;
    block-size: auto;
    aspect-ratio: 16 / 9;
    object-fit: cover;
  }

  /* ---------- Inhoud ---------- */
  .content {
    flex: 1;
    margin-block-start: -1.5rem;
    padding: 1rem 1rem 2rem;
    border-radius: 1.5rem 1.5rem 0 0;
    background-color: var(--color-white);

    @media (min-width: 60rem) {
      padding: 1.25rem 1.25rem 2.5rem;
    }

    p {
      margin: 0;
    }
  }

  .stadsdeel {
    display: inline-block;
    padding: 0.25rem 1rem;
    border-radius: 0.5rem;
    background-color: var(--color-green);
    color: var(--color-white);
    font-size: var(--font-size-small);
    font-weight: 700;
  }

  h2 {
    margin-block: 0.75rem 0.5rem;
    font-size: var(--font-size-large);
    line-height: 1.2;

    @media (min-width: 60rem) {
      font-size: var(--font-size-h4);
    }

    a {
      color: inherit;
      text-decoration: none;

      /* Link strekt zich uit over de hele kaart */
      &::after {
        content: '';
        position: absolute;
        inset: 0;
      }

      &:focus-visible {
        outline: none;
      }
    }
  }

  .article-card:hover h2 a {
    text-decoration: underline;
    text-decoration-color: var(--color-orange);
    text-decoration-thickness: 2px;
    text-underline-offset: 0.3em;
  }

  .intro {
    font-size: var(--font-size-small);
    line-height: 1.4;

    @media (min-width: 60rem) {
      font-size: var(--font-size-normal);
    }
  }
</style>