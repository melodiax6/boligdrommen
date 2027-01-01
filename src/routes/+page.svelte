<script lang="ts">
	import PriceComparison from '../lib/PriceComparison.svelte';
	import PriceTimeline from '../lib/PriceTimeline.svelte';
	import PriceSimulator from '../lib/PriceSimulator.svelte';
	import ArticleConclusion from '../lib/ArticleConclusion.svelte';
</script>

<svelte:head>
	<title>Boligdrømmen i Trondheim</title>
	<meta
		name="description"
		content="En interaktiv fortelling om boligprisutviklingen i Trondheim."
	/>
</svelte:head>

<main>
	<section class="hero">
		<div class="content">
			<h1>Boligdrømmen<br />i Trondheim.</h1>

			<p>
				Hvordan har boligmarkedet endret seg siden 2015, og hvordan skiller Trondheim seg fra resten
				av Norge?
			</p>

			<a href="#story">Utforsk historien ↓</a>
		</div>
	</section>

	<section id="story" class="story">
		<span class="number">44,4 %</span>

		<h2>Så mye har boligprisindeksen i Trondheim steget siden 2015.</h2>

		<p class="source">Kilde: SSB, tabell 07221, tredje kvartal 2026.</p>
	</section>

	<figure class="city-photo">
		<img
			src="/trondheim.jpg"
			alt="Fargerike trehus langs Nidelva i Trondheim"
			width="2048"
			height="1536"
			loading="lazy"
		/>

		<figcaption>
			Trondheim, 2023. Foto:
			<a href="https://www.pexels.com/photo/17241175/"> Daniel Shipilov / Pexels </a>
		</figcaption>
	</figure>

	<PriceComparison />
	<PriceTimeline />
	<PriceSimulator />
	<ArticleConclusion />
</main>

<style>
	:global(*) {
		box-sizing: border-box;
	}

	:global(body) {
		margin: 0;
		min-width: 0;
		background: #f5f2eb;
		color: #172c26;
		font-family: Arial, sans-serif;
	}

	:global(html) {
		scroll-behavior: smooth;
	}

	:global(button:focus-visible),
	:global(a:focus-visible),
	:global(input:focus-visible),
	:global(summary:focus-visible) {
		outline: 3px solid #ce996b;
		outline-offset: 4px;
	}

	main {
		width: 100%;
		min-width: 0;
	}

	.hero {
		min-height: 100svh;
		display: grid;
		grid-template-columns: minmax(0, 1fr);
		place-items: center;
		background: #172c26;
		color: #f5f2eb;
		padding: 32px;
	}

	.content {
		width: 100%;
		max-width: 1050px;
		min-width: 0;
	}

	h1 {
		font-family: Georgia, serif;
		font-size: clamp(32px, 9vw, 130px);
		font-weight: 400;
		line-height: 1;
		letter-spacing: -0.05em;
		margin: 0 0 32px;
		overflow-wrap: anywhere;
	}

	p {
		max-width: 580px;
		font-size: 20px;
		line-height: 1.6;
	}

	.hero a {
		display: inline-block;
		margin-top: 32px;
		color: inherit;
		text-decoration: none;
		border-bottom: 1px solid;
		padding-bottom: 8px;
	}

	.story {
		width: 100%;
		max-width: 800px;
		margin: auto;
		padding: 100px 24px;
	}

	.number {
		display: block;
		font-family: Georgia, serif;
		font-size: clamp(60px, 14vw, 150px);
		color: #a96539;
	}

	h2 {
		font-family: Georgia, serif;
		font-size: clamp(28px, 5vw, 44px);
		font-weight: 400;
		overflow-wrap: anywhere;
	}

	.source {
		font-size: 14px;
		color: #686e68;
	}

	.city-photo {
		width: 100%;
		max-width: 1200px;
		margin: 0 auto 60px;
		padding: 0 24px;
	}

	.city-photo img {
		display: block;
		width: 100%;
		max-width: 100%;
		height: auto;
	}

	.city-photo figcaption {
		margin-top: 12px;
		font-size: 12px;
		color: #686e68;
	}

	.city-photo a {
		color: inherit;
	}

	@media (max-width: 600px) {
		.hero {
			padding: 24px;
		}

		h1 {
			font-size: clamp(32px, 10.6vw, 54px);
		}

		p {
			font-size: 17px;
		}

		.story {
			padding: 64px 20px;
		}

		.city-photo {
			padding: 0 20px;
			margin-bottom: 24px;
		}
	}

	@media (prefers-reduced-motion: reduce) {
		:global(html) {
			scroll-behavior: auto;
		}
	}
</style>
