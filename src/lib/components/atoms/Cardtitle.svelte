
<script>
  let { href, children } = $props();
</script>

<h2 class="card-title"><a {href}>{@render children()}</a></h2>

<style>
  .card-title {
    margin-block: 0.75rem 0.5rem;
    font-size: var(--font-size-large);
    line-height: 1.2;

    @container page (min-width: 60rem) {
      font-size: var(--font-size-h4);
    }

    a {
      color: inherit;
      text-decoration: none;

     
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
</style>
