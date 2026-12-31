<script>
  let { href, text, classes, children } = $props();
</script>

<a {href} class={classes}>
  {@render children?.()}
  {text}
</a>

<style>
  a {
    border-radius: 24px;
  }

  .btn-large {
    background: var(--color-orange);
    padding: var(--spacing-s);
    font-size: 1.3em;
  }

  .btn-pill {
    color: var(--color-white); /* normal: white text */
    font-weight: bolder;
    border: 1px solid var(--color-white);
    padding: var(--spacing-xs) var(--spacing-s);
    transition:
      ease-in
      background 0.2s,
      color 0.2s;

    &:hover {
      background: var(--color-white); /* hover: white background */
      color: var(--button-colour); /* hover: district colour text */
    }
    &:focus-visible {
      outline: 3px solid var(--color-orange);
      outline-offset: 3px;
    }
  }

  .btn-b2-articles {
    position: relative; /* the underline is positioned relative to this */
    display: inline-flex;
    align-items: center;
    gap: var(--spacing-xs);
    padding: 0 0 var(--spacing-xs) 0; /* leaves room for the line at the bottom */
    color: var(--color-white);
    font-weight: bold;
    font-size: clamp(var(--font-size-small), 2vw, var(--font-size-normal));

    /* Animate the underline from left to right. */
    &::after {
      content: "";
      position: absolute;
      left: 0;
      bottom: 0;
      width: 100%; /* full width of the button */
      height: 2px;
      background-color: var(--color-white);
      transform: scaleX(0); /* hidden: squashed to 0 width */
      transform-origin: left; /* grows from the left side */
      transition: transform 300ms ease-in-out;
    }

    &:hover::after,
    &:focus-visible::after {
      transform: scaleX(1); /* full width */
    }

    &:focus-visible {
      outline: 3px solid var(--color-orange);
      outline-offset: 3px;
      border-radius: 24px;
    }
  }

  .btn-bread-crumb {
    position: relative;
    display: inline-block;

    &::after {
      content: "";
      position: absolute;
      left: 0;
      bottom: 0;
      width: 100%;
      height: 2px;
      background-color: currentColor; /* same colour as the text */
      transform: scaleX(0);
      transform-origin: left; /* underline from the left */
    }

    &:hover::after,
    &:focus-visible::after {
      transform: scaleX(1);
    }

    &:focus-visible {
      outline: 3px solid var(--color-orange);
      outline-offset: 3px;
    }

    @media (prefers-reduced-motion: no-preference) {
      &::after {
        transition: transform 300ms ease-in-out;
      }
    }
  }
</style>
