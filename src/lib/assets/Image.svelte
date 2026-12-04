<script>
  import { onMount } from 'svelte';
  import gsap from 'gsap';
  import { Draggable } from 'gsap/Draggable';

  let { src, alt = '' } = $props();
  let wrap = $state();

  onMount(() => {
    gsap.registerPlugin(Draggable);

    const [drag] = Draggable.create(wrap, {
      type: 'x,y', // sideways only, so scrolling still works
      onPress() {
        wrap.classList.add('active'); // image clears while touched
        gsap.killTweensOf(wrap);
      },
      onRelease() {
        wrap.classList.remove('active'); // ripples return
        // the image slides back, like control slipping away
        gsap.to(wrap, { x: 0, duration: 2.5, ease: 'elastic.out(1, 0.35)' });
      }
    });

    return () => drag.kill();
  });
</script>

<div class="wrap" bind:this={wrap}>
  <img class="sharp" {src} {alt} />
  <img class="rippled" {src} alt="" aria-hidden="true" />
</div>

<style>
  .wrap {
    position: relative;
    width: 100%;
    aspect-ratio: 1 / 1.2;
    cursor: grab;
  }

  img {
    position: absolute;
    inset: 0;
    width: 100%;
    height: 100%;
    object-fit: cover;
    display: block;
  }

  .rippled {
    filter: url(#liquid);
    transition: opacity 2s ease;
  }

  /* touch or drag: image clears fast */
  .wrap.active .rippled {
    transition-duration: 0.4s;
    opacity: 0;
  }

  /* mouse hover only on devices that have a real hover.
     On phones, hover "sticks" after a tap, which looks broken. */
  @media (hover: hover) {
    .wrap:hover .rippled {
      transition-duration: 0.4s;
      opacity: 0;
    }
  }
</style>