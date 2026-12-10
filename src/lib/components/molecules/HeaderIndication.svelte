<script>
  let { name, slug } = $props();
</script>

<div>
  <h2>
    <span class="intro">Je leest een verhaal uit</span>
    <span class="district-name">{name}</span>
  </h2>
  <a href="/{slug}" class="backto-articles">
    ← Alle verhalen uit {name}
  </a>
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

    .backto-articles {
      padding: 0 0 var(--spacing-xs) 0;
      overflow: hidden;
      color: var(--color-white);
      font-weight: bold;
      transition: ease-in;
      font-size: clamp(var(--font-size-small), 2vw, var(--font-size-normal));
      left: 0;

      /* Animate the underline from left to right. */
      &::after {
        content: "";
        position: absolute;
        left: var(--spacing-s);
        right: var(--spacing-s);
        bottom: -2px;
        height: 5px;
        background-color: var(--color-white);
        transform: scaleX(0);
        transform-origin: left;
        transition: transform 300ms ease-in-out;
      }

      &:hover::after {
        transform: scaleX(1.5);
      }
      
      &:focus-visible {
        outline: 3px solid orange;
        outline-offset: 3px;
        border-radius: 24px;
      }
    }
  }
</style>
