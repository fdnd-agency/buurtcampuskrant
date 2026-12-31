<script>
  import { page } from "$app/state";

  let { children } = $props();
</script>

<main>
  {@render children()}
</main>