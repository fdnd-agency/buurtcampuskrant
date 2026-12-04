<script>
  let { src, alt = '' } = $props()
</script>

<div class="wrap">
  <img class="sharp" {src} {alt} />
  <img class="rippled" {src} alt="" aria-hidden="true" />
</div>

<style>
  .wrap {
    position: relative;
    width: 100%;
    aspect-ratio: 1 / 1.2;
  }

  img {
    position: absolute;
    inset: 0;
    width: 100%;
    height: 100%;
    object-fit: cover;
    display: block;
  }

  /* slow fade back = control slipping away again (2s) */
  .rippled {
    filter: url(#liquid);
    transition: opacity 2s ease;
  }

  /* fast fade away on hover = the image clears (0.4s) */
  .wrap:hover .rippled {
    opacity: 0;
    transition-duration: 0.4s;
  }

  @media (max-width: 700px) {
    .rippled { filter: none; }
  }
</style>