<script>
  let { src, alt, width = 600, height = 338 } = $props();
</script>

<img {src} {alt} {width} {height} loading="lazy" >

<style>
  img {
    /* Onder de inhoud, zodat de witte kaart erover valt */
    position: relative;
    z-index: -1;
    display: block;
    inline-size: 100%;
    block-size: auto;
    aspect-ratio: 16 / 9;
    object-fit: cover;
  }
</style>