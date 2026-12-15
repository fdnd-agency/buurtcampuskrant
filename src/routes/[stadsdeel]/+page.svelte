<script>
  let { data } = $props();
</script>

<a href="/" class="back-link">Terug naar homepagina</a>

<h1>Artikelen van {data.district.name}</h1>

<div class="stories">
  {#each data.stories as story}
    <article class="story">
      <h2><a href="/{story.district}/{story.slug}">{story.title}</a></h2>
      <p>{story.intro}</p>
    </article>
  {/each}
</div>

<style>
  a {
    margin: var(--spacing-s) var(--spacing-xs) var(--spacing-xs);
  }
  
  h1 {
    margin: 1px var(--spacing-xs) 3px var(--spacing-xs);
  }

  .back-link {
    display: inline-block;
    margin-bottom: var(--spacing-s);
  }

  .stories {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(16rem, 1fr));
    gap: var(--spacing-s);
  }

  .story {
    padding: var(--spacing-s);
    border: 2px solid var(--color-white);
    border-radius: 12px;
  }
</style>