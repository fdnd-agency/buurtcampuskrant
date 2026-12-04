<script>
  /* ============================================================
     LIQUID BACKGROUND (Three.js)
     One fullscreen rectangle with a "shader" on it. The shader is
     a small program that runs on your graphics card and decides the
     color of every pixel, which is what makes it look like liquid.

     It starts calm and pale (Reality) and becomes stranger, more
     colorful and darker as you scroll down the page (Distortion).
     ============================================================ */
  import { onMount } from "svelte";
  import * as THREE from "three";
  import gsap from "gsap";
  import { ScrollTrigger } from "gsap/ScrollTrigger";

  let canvas; // connected to the <canvas> below with bind:this

  /* ----- THE SHADER: vertex part -----
     Just stretches the rectangle over the whole screen. Don't touch. */
  const vertexShader = `
    varying vec2 vUv;
    void main() {
      vUv = uv;
      gl_Position = vec4(position.xy, 0.0, 1.0);
    }
  `;

  /* ----- THE SHADER: fragment part (this is where the liquid is) -----
     fbm() makes smooth, cloudy noise. We feed noise into noise
     ("domain warping"), which creates swirling, liquid-like shapes.
     uIntensity goes from 0 (calm) to 1 (distorted). */
  const fragmentShader = `
    precision highp float;
    varying vec2 vUv;
    uniform float uTime;
    uniform vec2 uRes;
    uniform vec2 uMouse;
    uniform float uIntensity;

    float hash(vec2 p) {
      return fract(sin(dot(p, vec2(127.1, 311.7))) * 43758.5453);
    }

    float noise(vec2 p) {
      vec2 i = floor(p);
      vec2 f = fract(p);
      f = f * f * (3.0 - 2.0 * f);
      return mix(
        mix(hash(i), hash(i + vec2(1.0, 0.0)), f.x),
        mix(hash(i + vec2(0.0, 1.0)), hash(i + vec2(1.0, 1.0)), f.x),
        f.y
      );
    }

    float fbm(vec2 p) {
      float v = 0.0;
      float a = 0.5;
      for (int i = 0; i < 4; i++) { //fine detail or blurry (the higher, more noise, the lower, less noise)
        v += a * noise(p);
        p *= 2.0;
        a *= 0.5;
      }
      return v;
    }

    void main() {
      float aspect = uRes.x / uRes.y;
      vec2 uv = vUv;
      uv.x *= aspect;

      // SPEED: bigger number = faster flowing
      float t = uTime * 0.08;

      // WARP: how strongly the liquid twists (1.0 calm -> 4.0 chaos)
      float warp = mix(1.0, 6.0, uIntensity);

      // SIZE of the swirls: bigger number = smaller, busier swirls
      float scale = 1.2;

      vec2 q = vec2(
        fbm(uv * scale + t),
        fbm(uv * scale + vec2(5.2, 1.3) - t)
      );
      vec2 r = vec2(
        fbm(uv * scale + warp * q + vec2(1.7, 9.2) + t * 1.5),
        fbm(uv * scale + warp * q + vec2(8.3, 2.8) - t * 1.2)
      );
      float f = fbm(uv * scale + warp * r);

      // MOUSE: the liquid bulges where your cursor is
      vec2 mouse = uMouse;
      mouse.x *= aspect;
      float d = distance(uv, mouse);
      f += 0.25 * smoothstep(0.45, 0.0, d);

      // STRANGE COLORS: a rainbow-like palette (oily, iridescent).
      // Change the three numbers in vec3(...) to shift the colors.
      // vec3 strange = 0.5 + 0.5 * cos(
      //   6.28318 * (f * 1.2 + vec3(0.0, 0.33, 0.67) + uIntensity * 0.5 + r.x * 0.5)
      // );

      // PALETTE: edit these four colors (red, green, blue from 0 to 1)
      // vec3 c1 = vec3(1.00, 0.72, 0.90); // pastel pink
      // vec3 c2 = vec3(0.91, 0.47, 0.78); // magenta
      // vec3 c3 = vec3(0.77, 0.71, 0.99); // lavender
      // vec3 c4 = vec3(0.65, 0.85, 1.00); // baby blue

      vec3 c1 = vec3(1.00, 0.52, 0.70); // pastel pink
      vec3 c2 = vec3(0.61, 0.17, 0.48); // magenta
      vec3 c3 = vec3(0.77, 0.71, 0.99); // lavender
      vec3 c4 = vec3(0.65, 0.85, 1.00); // baby blue
      vec3 c5 = vec3(1.00, 0.96, 0.65); // pastel yellow
      vec3 c6 = vec3(0.70, 0.95, 0.78); // mint green
      vec3 ink = vec3(0.06, 0.05, 0.08); // near-black

      // float g = clamp(f * 1.3 + (r.x - 0.5) * 0.6, 0.0, 1.0);
      // g = a 0 to 1 value that decides which color a pixel gets
      float g = smoothstep(0.2, 0.8, f + (r.x - 0.5) * 0.5);
      // vec3 strange = mix(c1, c2, smoothstep(0.0, 0.35, g));
      // strange = mix(strange, c3, smoothstep(0.3, 0.65, g));
      // strange = mix(strange, c4, smoothstep(0.6, 1.0, g));

      // walk through the colors from low g to high g
      vec3 strange = mix(c1, c2, smoothstep(0.10, 0.30, g));
      strange = mix(strange, c3, smoothstep(0.25, 0.45, g));
      strange = mix(strange, c4, smoothstep(0.40, 0.60, g));
      strange = mix(strange, c6, smoothstep(0.55, 0.75, g));
      strange = mix(strange, c5, smoothstep(0.70, 0.90, g));

      // more magenta as you go deeper (0.3 = how much)
      // strange = mix(strange, c2, uIntensity * 0.3);

      // BLACK: the lowest areas turn into dark ink.
      // 0.08 = a tiny hint at the start, 0.2 = bigger black patches at the end
      float inkAmt = mix(0.08, 0.2, uIntensity);
      strange = mix(ink, strange, smoothstep(0.0, inkAmt, g));

      // more magenta as you go deeper (0.3 = how much)
      strange = mix(strange, c2, uIntensity * 0.3);

      
      // CALM COLORS: the pale start. Change these two colors for a different Reality.
      vec3 calm = mix(vec3(0.94, 0.93, 0.91), vec3(0.72, 0.78, 0.85), f);

      // blend from calm to strange as intensity grows
      vec3 col = mix(calm, strange, smoothstep(0.0, 0.5, uIntensity));

      // DARKENING near the end (0.55 = how dark it gets)
      // col *= mix(1.0, 0.55, smoothstep(0.5, 1.0, uIntensity));
      col = mix(col, vec3(0.25, 0.08, 0.30), smoothstep(0.6, 1.0, uIntensity) * 0.6);

      gl_FragColor = vec4(col, 1.0);
    }
  `;

  onMount(() => {
    gsap.registerPlugin(ScrollTrigger);

    /* ----- SETUP: renderer, scene, camera ----- */
    const renderer = new THREE.WebGLRenderer({ canvas, antialias: false });
    // pixel ratio capped at 1.5 so it stays fast on high-resolution screens
    renderer.setPixelRatio(window.innerWidth < 700 ? 0.5 : 0.75);
    renderer.setSize(window.innerWidth, window.innerHeight);

    const scene = new THREE.Scene();
    const camera = new THREE.OrthographicCamera(-1, 1, 1, -1, 0, 1);

    /* ----- UNIFORMS: values we send from JavaScript to the shader ----- */
    const uniforms = {
      uTime: { value: 0 },
      uRes: { value: new THREE.Vector2(window.innerWidth, window.innerHeight) },
      uMouse: { value: new THREE.Vector2(0.5, 0.5) },
      uIntensity: { value: 0 },
    };

    const material = new THREE.ShaderMaterial({
      vertexShader,
      fragmentShader,
      uniforms,
    });
    const geometry = new THREE.PlaneGeometry(2, 2);
    scene.add(new THREE.Mesh(geometry, material));

    /* ----- MOUSE: the liquid follows your cursor smoothly ----- */
    const mouseTarget = new THREE.Vector2(0.5, 0.5);
    function onMove(e) {
      mouseTarget.x = e.clientX / window.innerWidth;
      mouseTarget.y = 1 - e.clientY / window.innerHeight;
    }
    window.addEventListener("pointermove", onMove);

    /* ----- RESIZE ----- */
    function onResize() {
      renderer.setSize(window.innerWidth, window.innerHeight);
      uniforms.uRes.value.set(window.innerWidth, window.innerHeight);
    }
    window.addEventListener("resize", onResize);

    /* ----- SCROLL: page scroll (0 to 1) controls the intensity -----
       To make the distortion start later, raise the exponent
       (try 2 or 3). Lower than 1 makes it start earlier. */
    const intensityCurve = 1.5;
    const trigger = ScrollTrigger.create({
      start: 0,
      end: "max",
      onUpdate: (self) => {
        uniforms.uIntensity.value = Math.pow(self.progress, intensityCurve);
      },
    });

    /* ----- ANIMATION LOOP: runs every frame ----- */
    const clock = new THREE.Clock();
    renderer.setAnimationLoop(() => {
      uniforms.uTime.value = clock.getElapsedTime();
      // 0.05 = how lazily the liquid follows the mouse (smaller = lazier)
      uniforms.uMouse.value.lerp(mouseTarget, 0.05);
      renderer.render(scene, camera);
    });

    /* ----- CLEANUP: when leaving the page ----- */
    return () => {
      renderer.setAnimationLoop(null);
      window.removeEventListener("pointermove", onMove);
      window.removeEventListener("resize", onResize);
      trigger.kill();
      geometry.dispose();
      material.dispose();
      renderer.dispose();
    };
  });
</script>

<canvas bind:this={canvas}></canvas>

<style>
  /* Fixed behind everything, never blocks clicks or the mouse */
  canvas {
    position: fixed;
    inset: 0;
    width: 100%;
    height: 100%;
    z-index: -1;
    pointer-events: none;
    display: block;
  }
</style>
