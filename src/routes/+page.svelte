<script>
  import {
    FirstEscape,
    NewWorld,
    Hallucination,
    SleepParalysis,
    NoControl,
    EscapeImage
  } from "$lib";
  /* ============================================================
     1. IMPORTS
     - onMount: runs code once the page exists in the browser
     - gsap: the animation library
     - ScrollTrigger: GSAP plugin that ties animations to scrolling
     ============================================================ */
  import { onMount } from "svelte";
  import gsap from "gsap";
  import { ScrollTrigger } from "gsap/ScrollTrigger";

  /* ============================================================
     2. TEXT SPLITTING
     Splits text into separate letters so each can move on its own.
     - letters: "ESCAPE" becomes ["E","S","C","A","P","E"]
     - endingWords: the ending sentence becomes a list of words,
       and each word a list of letters.
     TO CHANGE THE ENDING TEXT: edit the string below.
     ============================================================ */
  const letters = "ESCAPE".split("");
  const endingWords = "HOW LONG CAN YOU STAY?"
    .split(" ")
    .map((w) => w.split(""));

  /* ============================================================
     3. ALL ANIMATIONS (they start once the page is in the browser)
     ============================================================ */
  onMount(() => {
    /* ----- 3a. ENTRANCE ANIMATIONS (play once on page load) -----
       gsap.from = start at this state, animate to the normal CSS state.
       y: how far below it starts | opacity: 0 = invisible at start
       duration: seconds | delay: wait before starting
       ease: how the movement feels (try "power1.out" for gentler) */
    gsap.from(".hero-title", {
      y: 100,
      opacity: 0,
      duration: 1.4,
      ease: "power4.out",
    });

    gsap.from(".hero-subtitle", {
      y: 40,
      opacity: 0,
      duration: 1,
      delay: 0.3,
      ease: "power3.out",
    });

    gsap.from(".gallery-item", {
      y: 80,
      opacity: 0,
      duration: 1,
      stagger: 0.15, // seconds between each item starting
      delay: 0.5,
      ease: "power3.out",
    });

    // Must be called once before using ScrollTrigger
    gsap.registerPlugin(ScrollTrigger);

    /* ----- 3b. MOUSE REPEL (ending letters flee from the cursor) -----
       Every time the mouse moves, each letter checks its distance to
       the mouse. If it is close enough, it gets pushed away.
       DIALS:
       - radius: size of the mouse's "force field" (bigger = more letters react)
       - push: how far letters get thrown (bigger = more violent)
       - the "* 40" in rotation: how much letters spin
       - duration: how slowly they float away (try 3 for dreamier)
       - "+=" means "add to where it already is", so letters keep
         drifting further and never come back. Remove "+=" and use
         plain numbers if you want them to return. */
    const endLetters = gsap.utils.toArray(".e-letter");
    const radius = 250;
    const push = 220;

    function onMove(e) {
      endLetters.forEach((el) => {
        const r = el.getBoundingClientRect();
        // distance from the mouse to the middle of this letter
        const dx = r.left + r.width / 2 - e.clientX;
        const dy = r.top + r.height / 2 - e.clientY;
        const dist = Math.hypot(dx, dy) || 1;

        if (dist < radius) {
          // closer to the mouse = pushed harder
          const power = (1 - dist / radius) * push;
          gsap.to(el, {
            x: `+=${(dx / dist) * power}`,
            y: `+=${(dy / dist) * power}`,
            rotation: `+=${(Math.random() - 0.5) * 40}`,
            duration: 1.2,
            ease: "power3.out",
            overwrite: "auto",
          });
        }
      });
    }

    window.addEventListener("pointermove", onMove);

    /* ----- 3c. SCROLL ANIMATIONS (grouped so they can be cleaned up) -----
       scrub: true = the animation follows the scrollbar exactly
       scrub: 1 (or higher) = follows with a delay (floatier feeling)
       trigger: the element that decides WHEN the animation happens
       start: "top bottom" = when the TOP of the trigger hits the
              BOTTOM of the screen
       end: "bottom top" = when the BOTTOM of the trigger leaves the TOP */
    const ctx = gsap.context(() => {
      // REALITY -> ESCAPE: hero letters drift apart while scrolling past
      // DIALS: y = up/down distance, x = sideways spread,
      // rotation = tilt per letter. Bigger numbers = more chaos.
      gsap.to(".letter", {
        y: (i) => (i % 2 === 0 ? -150 : 150),
        x: (i) => i * 40,
        rotation: (i) => (i - 2.5) * 15,
        scrollTrigger: {
          trigger: ".hero",
          start: "top top",
          end: "bottom top",
          scrub: true,
        },
      });

      // ESCAPE: every gallery item floats sideways as it passes
      // Even items go right (200), odd items go left (-200).
      // DIALS: x distance, rotation tilt, scrub delay.
      gsap.utils.toArray(".gallery-item").forEach((item, i) => {
        gsap.to(item, {
          x: i % 2 === 0 ? 200 : -200,
          rotation: i % 2 === 0 ? 6 : -6,
          scrollTrigger: {
            trigger: item,
            start: "top bottom",
            end: "bottom top",
            scrub: 1,
          },
        });
      });

      // LIQUID EFFECT: the SVG filter (see markup) melts the images
      // #disp scale: how strongly images warp (40 = subtle, 400 = chaos)
      gsap.to("#disp", {
        attr: { scale: 150 },
        scrollTrigger: {
          trigger: ".gallery",
          start: "top 80%",
          end: "bottom bottom",
          scrub: true,
        },
      });

      // #turb baseFrequency: the "texture" of the ripples
      // (higher numbers = smaller, busier ripples)
      gsap.to("#turb", {
        attr: { baseFrequency: "0.02 0.06" },
        scrollTrigger: {
          trigger: ".gallery",
          start: "top 80%",
          end: "bottom bottom",
          scrub: true,
        },
      });
    });

    /* ----- 3d. DISTORTION (the unsettling part) -----
       Note: these two are outside gsap.context above. That is fine
       for now, they still work. */

    // The ending text stretches, grows and tilts as you scroll in
    // DIALS: letterSpacing (gap between letters), scale (size),
    // rotation (tilt in degrees)
    gsap.to(".ending p", {
      letterSpacing: "0.3em",
      scale: 1.1,
      rotation: -4,
      scrollTrigger: {
        trigger: ".ending",
        start: "top bottom",
        end: "bottom bottom",
        scrub: true,
      },
    });

    // The whole page slowly turns dark as you go deeper
    // DIALS: the two colors, and scrub: 3 (higher = slower fade)
    gsap.to("body", {
      backgroundColor: "#1a1a1f",
      color: "#f1eee8",
      scrollTrigger: {
        trigger: ".gallery",
        start: "60% bottom",
        end: "bottom bottom",
        scrub: 3,
      },
    });

    /* ----- 3e. CLEANUP -----
       Runs when you leave the page. Removes the mouse listener and
       undoes the animations so nothing keeps running in the background. */
    return () => {
      window.removeEventListener("pointermove", onMove);
      ctx.revert();
    };
  });
</script>

<svelte:head>
  <title>Escape</title>
  <meta name="description" content="A small experimental space." />
</svelte:head>

<main>
  <!-- LIQUID FILTER (invisible, 0x0 size)
       feTurbulence makes a noisy "ripple map".
       feDisplacementMap uses that map to push the pixels of the image around.
       scale="0" = no warping at the start. GSAP increases it on scroll.
       It is applied to images with "filter: url(#liquid)" in the CSS. -->
  <svg width="0" height="0" style="position:absolute">
    <filter id="liquid">
      <feTurbulence
        id="turb"
        type="fractalNoise"
        baseFrequency="0.01 0.01"
        numOctaves="2"
        result="noise"
      />
      <feDisplacementMap id="disp" in="SourceGraphic" in2="noise" scale="0" />
    </filter>
  </svg>

  <!-- SECTION 1: HERO (Reality). Each letter is its own <span class="letter">
       so GSAP can move them separately. To change the word, edit "letters" in the script. -->
  <section class="hero">
    <p class="eyebrow">A PLACE TO DISAPPEAR</p>

    <h1 class="hero-title">
      {#each letters as letter}
        <span class="letter">{letter}</span>
      {/each}
    </h1>

    <p class="hero-subtitle">For a moment, forget where you are.</p>
  </section>

  <!-- SECTION 2: GALLERY (Escape). The gradients are placeholders.
       Replace a gradient by changing the CSS class (.image-one etc.)
       or by swapping the <div class="image"> for an <img>. -->
  <section class="gallery">
    <div class="gallery-item item-large">
      <EscapeImage src={NewWorld} alt="Describe the image here" class="image image-one"/>
      <p>01 — DREAM</p>
    </div>

    <div class="gallery-item item-small">
      <EscapeImage src={Hallucination} alt="Describe the image here" class="image image-two"/>
      <p>02 — DRIFT</p>
    </div>

    <div class="gallery-item item-medium">
      <EscapeImage src={SleepParalysis} alt="Describe the image here"  class="image image-three"/>
      <p>03 — ELSEWHERE</p>
    </div>

    <div class="gallery-item item-large">
      <EscapeImage src{NoControl} alt="No control over y" class="image image-four"/>
      <p>04 — LOST</p>
    </div>
  </section>

  <!-- SECTION 3: ENDING (Distortion). Letters flee from the mouse.
       Keep the structure: section.ending > p > span.word > span.e-letter.
       The CSS and the JavaScript both look for these class names. -->
  <section class="ending">
    <p>
      {#each endingWords as word}
        <span class="word">
          {#each word as letter}
            <span class="e-letter">{letter}</span>
          {/each}
        </span>{" "}
      {/each}
    </p>
  </section>
</main>

<style>
  /* ============================================================
     GLOBAL BASICS
     :global(...) makes the style apply to the whole page, not just
     this component (needed for body, html, *).
     ============================================================ */
  :global(*) {
    box-sizing: border-box; /* padding no longer makes boxes bigger */
  }

  :global(html) {
    scroll-behavior: smooth;
  }

  /* Starting colors. GSAP changes these to dark while scrolling. */
  :global(body) {
    margin: 0;
    background: #f1eee8;
    color: #151515;
    font-family: Arial, Helvetica, sans-serif;
  }

  /* overflow: hidden hides anything that floats outside the screen.
     This is why flying letters disappear instead of making scrollbars. */
  main {
    overflow: hidden;
  }

  /* ============================================================
     HERO
     ============================================================ */
  .hero {
    min-height: 100svh; /* at least one full screen tall */
    padding: 2rem;
    display: flex;
    flex-direction: column;
    justify-content: space-between;
  }

  /* inline-block is REQUIRED, otherwise transforms (x, y, rotation)
     don't work on a span. */
  .letter {
    display: inline-block;
  }

  .word,
  .e-letter {
    display: inline-block;
  }

  .eyebrow {
    margin: 0;
    font-size: 0.75rem;
    letter-spacing: 0.15em;
  }

  /* clamp(min, flexible, max) = text size that scales with the screen */
  .hero-title {
    margin: 0;
    font-size: clamp(6rem, 24vw, 22rem);
    line-height: 0.75;
    font-weight: 800;
    letter-spacing: -0.08em;
  }

  .hero-subtitle {
    max-width: 20rem;
    margin: 0;
    font-size: 1rem;
    line-height: 1.4;
  }

  /* ============================================================
     GALLERY
     ============================================================ */
  /* gap = space between images. Make it smaller for a denser feel. */
  .gallery {
    padding: 10rem 5vw 20rem;
    display: flex;
    flex-direction: column;
    gap: 15rem;
  }

  .gallery-item {
    width: 45vw;
    max-width: 700px;
  }

  .gallery-item p {
    margin: 0.75rem 0 0;
    font-size: 0.7rem;
    letter-spacing: 0.12em;
  }

  /* Sizes and horizontal positions of the gallery items.
     align-self: flex-start = left, center = middle, flex-end = right */
  .item-large {
    width: 60vw;
    align-self: flex-start;
  }

  .item-small {
    width: 25vw;
    align-self: flex-end;
  }

  .item-medium {
    width: 40vw;
    align-self: center;
  }

  /* Placeholder colors. Change the hex colors for your own palette. */
  /* .image-one {
    background: linear-gradient(135deg, #d9d4c8 0%, #7d8174 45%, #252725 100%);
  }

  .image-two {
    background: linear-gradient(160deg, #b7c8c0 0%, #687c79 50%, #273b3a 100%);
  }

  .image-three {
    background: linear-gradient(45deg, #d8c6b8 0%, #9d7165 50%, #382c2b 100%);
  }

  .image-four {
    background: linear-gradient(120deg, #c4c0d0 0%, #756c8c 50%, #28262f 100%);
  } */

  /* ============================================================
     ENDING
     ============================================================ */
  .ending {
    min-height: 80vh;
    display: grid;
    place-items: center; /* centers the text on both axes */
    padding: 2rem;
  }

  .ending p {
    font-size: clamp(2rem, 8vw, 8rem);
    line-height: 0.9;
    letter-spacing: -0.05em;
    text-align: center;
    margin: 0;
  }

  /* ============================================================
     MOBILE (screens 700px wide or smaller)
     ============================================================ */
  @media (max-width: 700px) {
    .hero {
      padding: 1.25rem;
    }

    .gallery {
      padding-top: 6rem;
      gap: 10rem;
    }

    .item-large,
    .item-medium,
    .item-small {
      width: 80vw;
    }

    .item-small {
      align-self: flex-start;
    }
  }
</style>
