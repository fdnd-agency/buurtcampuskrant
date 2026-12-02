<script>
  let { name } = $props();
</script>

<p>Je leest een verhaal uit</p>
<span>{name}</span>

<style>
  p {
    margin: var(--xs) 0;
    font-size: clamp(var(--font-size-normal), 2vw, var(--font-size-large));
    font-style: normal;
  }
  span {
    font-size: clamp(1.25rem, 4vw, var(--district-heading));
    font-weight: bold;
    margin: var(--xs) 0;
    font-weight: 900;
    letter-spacing: -1.5px;
  }
</style>