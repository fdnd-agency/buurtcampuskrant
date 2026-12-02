<script>
  let { name, slug } = $props();
</script>

<a href="/{slug}" class="backto-articles">
  ← Alle verhalen uit {name}
</a>

<style>
  .backto-articles {
    padding: 0 0 var(--xs) 0;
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
      left: var(--s);
      right: var(--s);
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
  }
</style>