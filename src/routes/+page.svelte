<script>
  let { data } = $props();

  let districts = $derived([...new Set(data.stories.map((story) => story.district))]);
</script>

<h1>Buurtcampuskrant</h1>

<section class="districts">
  <h2>Kies een stadsdeel om een krant te lezen</h2>

  <ul class="district-list">
    {#each districts as district}
      <li>
        <a href="/{district}" class="district-card">{district}</a>
      </li>
    {/each}
  </ul>
</section>

<style>
  .districts {
    display: flex;
    flex-direction: column;
    gap: var(--spacing-xs);
  }

  .district-list {
    list-style: none;
    padding: 0;
    margin: 0;
    display: flex;
    flex-direction: column;
    gap: var(--spacing-xs);
    width: fit-content;
  }

  .district-card {
    display: block; /* makes the whole button clickable, not just the text */
    padding: var(--spacing-xs);
    border: 2px solid var(--color-navy);
    border-radius: 12px;
    color: var(--color-navy);
    font-weight: bold;
    text-align: center;
    text-transform: capitalize; /* "noord" becomes "Noord" */
    text-decoration: none;
    transition: background-color 200ms ease-in-out, color 200ms ease-in-out;
  }

  .district-card:hover,
  .district-card:focus-visible {
    background-color: var(--color-navy);
    color: var(--color-white);
  }

  .district-card:focus-visible {
    outline: 3px solid var(--color-orange);
    outline-offset: 3px;
  }
</style>