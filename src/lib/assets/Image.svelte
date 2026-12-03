<script>
  let {
    src,
    alt = ''
  } = $props()
</script>

<img {src} {alt}/>

<style>
  /* The filter line below connects the images to the liquid SVG filter */
  img {
    width: 100%;
    aspect-ratio: 1 / 1.2;
    object-fit: cover;
    background: #ccc;
    filter: url(#liquid);
  }
</style>