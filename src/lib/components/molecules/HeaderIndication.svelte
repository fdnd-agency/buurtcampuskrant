<script>
  import { Button, Arrow } from "$lib";
  
  let { name, slug } = $props();
</script>

<div>
  <h2>
    <span class="intro">Je leest een verhaal uit</span>
    <span class="district-name">{name}</span>
  </h2>
  <Button href="/{slug}" text="Alle verhalen uit {name}" classes="btn-b2-articles">
    <!-- <img src={BlackArrow} alt="" width="24" height="24" /> -->
    <Arrow class="article-arrow"/>
  </Button>
</div>

<style>
  div {
    display: flex;
    flex-direction: column;
    align-items: start;
    justify-content: center;
    text-align: left;
    width: fit-content;
    height: fit-content;

    h2 {
      margin: 0;
      font-family: 'ArialBold', Futura, "Century Gothic", sans-serif;
    }

    .intro {
      display: block;
      margin: var(--spacing-xs) 0;
      font-size: clamp(var(--font-size-normal), 2vw, var(--font-size-large));
      font-style: normal;
    }

    .district-name {
      display: block;
      font-size: clamp(1.25rem, 4vw, var(--district-heading));
      margin: var(--spacing-xs) 0;
      font-weight: 900;
      letter-spacing: -1.5px;
    }
  }
</style>
