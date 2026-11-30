<script>
  let { name } = $props();
</script>

<p>Je leest een verhaal uit</p>
<span>{name}</span>

<style>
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
</style>