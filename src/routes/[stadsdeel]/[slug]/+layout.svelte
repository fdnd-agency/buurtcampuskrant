<script>
  import { page } from "$app/state";
  import moestuin from "$lib/assets/moestuin.png";
  import { DISTRICTS } from "$lib/districts";

  // Get the current district from the story data.
  const district = $derived(
    DISTRICTS.find((d) => d.slug === page.data.story?.district),
  );
</script>

<!-- Use the district colour as the section background. -->
<section style:background-color={district.colour}>
  <header class="indication">
    <p>Je leest een verhaal uit</p>
    <span>{district.name}</span>
    <a href="/{page.data.story.district}" class="backto-articles">
      ← Alle verhalen uit {district.name}
    </a>
  </header>

  <!-- Navigation links to the other districts. -->
  <nav aria-label="Andere stadsdelen" style:color={district.colour}>
    {#each DISTRICTS as district}
      <a href="/{district.slug}" class="district-name">
        {district.name}
      </a>
    {/each}

    <img alt="moestuin" src={moestuin} width="150" height="150" />
  </nav>
</section>

<style>
  section{
    margin: 0;
    padding: var(--s) var(--m);
    color: var(--color-white);
    display: flex;
    align-items: center;
    height: fit-content;
    width: auto;
    justify-content: space-between;
    font-family: Futura, "Century Gothic", sans-serif;
    header {
      display: flex;
      flex-direction: column;
      align-items: start;
      justify-content: center;
      text-align: center;

      width: fit-content;
      height: fit-content;
      p {
        margin: var(--xs) 0;
      }
      span {
        font-size: var(--district-heading);
        font-weight: bold;
        margin: var(--xs) 0;
        font-weight: 900;
        letter-spacing: -1.5px;
      }
      .backto-articles {
        transition: ease-in;
        overflow: hidden;
        position: relative;
        font-weight: bolder;
        padding: 0 0 var(--xs) 0;

        /* Animate the underline from left to right. */
        &::after {
          content: "";
          position: absolute;
          left: var(--s);
          right: var(--s);
          bottom:-2px;
          height: 5px;
          background-color: var(--color-white);
          transform: scaleX(0);
          transform-origin: left;
          transition: transform 300ms ease-in-out;
        }
        &:hover::after {
          transform: scaleX(1.5);
        }
      }   
    }
    nav {
      display: flex;
      flex-direction: row;
      align-items: center;
      align-self: flex-end;
      gap: var(--s);
      width: fit-content;
      height: fit-content;
      .district-name {
         font-weight: bolder;
         border: 1px solid var(--color-white);
         border-radius: 24px;
         padding: var(--xs) var(--s);

         /* Smoothly animate the pill's hover effects. */
         transition:
          background-color 300ms ease-in-out,
          color 300ms ease-in-out,
          transform 300ms ease-in-out;
         &:hover {
          background-color: var(--color-white);
          color: var(--district-colour);
          transform: translateY(-5px);
        }

        /* Keep keyboard navigation visually accessible. */
        &:focus-visible {
          background-color: var(--color-white);
          color: var(--district-colour);
          outline-offset: 4px;
        }
      }
      img { 
        margin: var(--xs) 0;
      }
    }
    a {
      text-decoration: none;
      color: var(--color-white);
      margin: var(--xs) 0;
    }
  }
</style>
