<script>
	import { onMount } from 'svelte';
	import gsap from 'gsap';

	const letters = 'ESCAPE'.split('');

	onMount(() => {
		gsap.from('.hero-title', {
			y: 100,
			opacity: 0,
			duration: 1.4,
			ease: 'power4.out'
		});

		gsap.from('.hero-subtitle', {
			y: 40,
			opacity: 0,
			duration: 1,
			delay: 0.3,
			ease: 'power3.out'
		});
		
		gsap.from('.gallery-item', {
			y: 80,
			opacity: 0,
			duration: 1,
			stagger: 0.15,
			delay: 0.5,
			ease: 'power3.out'
		});
	});
</script>

<svelte:head>
	<title>Escape</title>
	<meta
		name="description"
		content="A small experimental space."
	/>
</svelte:head>

<main>
	<section class="hero">
		<p class="eyebrow">A PLACE TO DISAPPEAR</p>

		<h1 class="hero-title">
			{#each letters as letter}
				<span class="letter">{letter}</span>
			{/each}
		</h1>

		<p class="hero-subtitle">
			For a moment, forget where you are.
		</p>
	</section>

	<section class="gallery">
		<div class="gallery-item item-large">
			<div class="image image-one"></div>
			<p>01 — DREAM</p>
		</div>

		<div class="gallery-item item-small">
			<div class="image image-two"></div>
			<p>02 — DRIFT</p>
		</div>

		<div class="gallery-item item-medium">
			<div class="image image-three"></div>
			<p>03 — ELSEWHERE</p>
		</div>

		<div class="gallery-item item-large">
			<div class="image image-four"></div>
			<p>04 — LOST</p>
		</div>
	</section>

	<section class="ending">
		<p>HOW LONG CAN YOU STAY?</p>
	</section>
</main>

<style>
	:global(*) {
		box-sizing: border-box;
	}

	:global(html) {
		scroll-behavior: smooth;
	}

	:global(body) {
		margin: 0;
		background: #f1eee8;
		color: #151515;
		font-family:
			Arial,
			Helvetica,
			sans-serif;
	}

	main {
		overflow: hidden;
	}

	.hero {
		min-height: 100svh;
		padding: 2rem;
		display: flex;
		flex-direction: column;
		justify-content: space-between;
	}

	.letter {
		display: inline-block;
	}

	.eyebrow {
		margin: 0;
		font-size: 0.75rem;
		letter-spacing: 0.15em;
	}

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

	.image {
		width: 100%;
		aspect-ratio: 1 / 1.2;
		background: #ccc;
	}

	.image-one {
		background:
			linear-gradient(
				135deg,
				#d9d4c8 0%,
				#7d8174 45%,
				#252725 100%
			);
	}

	.image-two {
		background:
			linear-gradient(
				160deg,
				#b7c8c0 0%,
				#687c79 50%,
				#273b3a 100%
			);
	}

	.image-three {
		background:
			linear-gradient(
				45deg,
				#d8c6b8 0%,
				#9d7165 50%,
				#382c2b 100%
			);
	}

	.image-four {
		background:
			linear-gradient(
				120deg,
				#c4c0d0 0%,
				#756c8c 50%,
				#28262f 100%
			);
	}

	.ending {
		min-height: 80vh;
		display: grid;
		place-items: center;
		padding: 2rem;
	}

	.ending p {
		font-size: clamp(2rem, 8vw, 8rem);
		line-height: 0.9;
		letter-spacing: -0.05em;
		text-align: center;
		margin: 0;
	}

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