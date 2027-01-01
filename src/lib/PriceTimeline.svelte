<script lang="ts">
	import { onMount } from 'svelte';
	import Chart from 'chart.js/auto';
	import data from './boligdata.json';

	let canvas: HTMLCanvasElement;
	let story: HTMLElement;

	let activeStep = $state(0);

	let chart: Chart<'line', (number | null)[], string> | undefined;

	const quarters = Object.keys(data.dimension.Tid.category.index);
	const regions = data.dimension.Region.category.index;

	const steps = [
		{
			period: '2015–2019',
			end: '2019K4',
			title: 'Utgangspunktet',
			text: 'I 2015 hadde byene omtrent samme indeksnivå. I årene som fulgte, økte prisindeksen raskere i Oslo enn i Trondheim.'
		},
		{
			period: '2020–2022',
			end: '2022K4',
			title: 'Sterkere prisvekst',
			text: 'Prisindeksen steg tydelig i denne perioden, både i Trondheim og i resten av landet.'
		},
		{
			period: '2023–2026',
			end: '2026K3',
			title: 'Et økende gap',
			text: 'I tredje kvartal 2026 lå prisindeksen 44,4 prosent over 2015-nivået i Trondheim, mot 70,5 prosent i Oslo og Bærum.'
		}
	];

	const series = [
		{ code: '004', label: 'Trondheim', color: '#a96539' },
		{ code: 'TOTAL', label: 'Hele landet', color: '#8a9e94' },
		{ code: '001', label: 'Oslo/Bærum', color: '#172c26' }
	] as const;

	function getPrices(region: keyof typeof regions, step: number) {
		const start = regions[region] * quarters.length;
		const end = quarters.indexOf(steps[step].end);

		return data.value
			.slice(start, start + quarters.length)
			.map((value, index) => (index <= end ? value : null));
	}

	function activateStep(index: number) {
		activeStep = index;

		if (!chart) return;

		chart.data.datasets.forEach((dataset, i) => {
			dataset.data = getPrices(series[i].code, index);
		});

		chart.update();
	}

	onMount(() => {
		chart = new Chart(canvas, {
			type: 'line',

			data: {
				labels: quarters,
				datasets: series.map((region) => ({
					label: region.label,
					data: getPrices(region.code, activeStep),
					borderColor: region.color,
					backgroundColor: region.color,
					borderWidth: region.code === '004' ? 3 : 2,
					borderDash: region.code === 'TOTAL' ? [5, 5] : [],
					pointRadius: 0,
					pointHoverRadius: 5,
					tension: 0
				}))
			},

			options: {
				responsive: true,
				maintainAspectRatio: false,

				animation: window.matchMedia('(prefers-reduced-motion: reduce)').matches
					? false
					: { duration: 350 },

				interaction: {
					mode: 'index',
					intersect: false
				},

				plugins: {
					legend: {
						position: 'bottom',
						labels: {
							usePointStyle: true,
							boxWidth: 8,
							font: { size: 11 }
						}
					}
				},

				scales: {
					x: {
						grid: { display: false },
						ticks: {
							maxTicksLimit: 6,
							maxRotation: 0
						}
					},

					y: {
						min: 90,
						max: 180,
						title: {
							display: true,
							text: 'Prisindeks (2015 = 100)'
						},
						grid: {
							color: '#dfddd4'
						}
					}
				}
			}
		});

		const isMobile = window.matchMedia('(max-width: 768px)').matches;

		const observer = new IntersectionObserver(
			(entries) => {
				entries.forEach((entry) => {
					if (entry.isIntersecting) {
						const index = Number((entry.target as HTMLElement).dataset.step);

						activateStep(index);
					}
				});
			},
			{
				rootMargin: isMobile ? '-60% 0px -15% 0px' : '-35% 0px -35% 0px',
				threshold: 0
			}
		);

		story.querySelectorAll('[data-step]').forEach((element) => {
			observer.observe(element);
		});

		return () => {
			observer.disconnect();
			chart?.destroy();
		};
	});
</script>

<section class="timeline">
	<header>
		<h2>Elleve år med prisendringer.</h2>

		<p>Følg utviklingen i boligmarkedet fra 2015 til 2026.</p>
	</header>

	<div class="story-grid" bind:this={story}>
		<div class="visual">
			<div class="period">{steps[activeStep].period}</div>

			<div class="controls">
				{#each steps as step, i (step.period)}
					<button
						class={{ active: activeStep === i }}
						aria-pressed={activeStep === i}
						onclick={() => activateStep(i)}
					>
						{step.period}
					</button>
				{/each}
			</div>

			<div
				class="chart-container"
				role="img"
				aria-label="Utvikling i boligprisindeksen for Trondheim, Oslo og hele landet"
			>
				<canvas bind:this={canvas}></canvas>
			</div>
		</div>

		<div class="steps">
			{#each steps as step, i (step.period)}
				<article class={{ step: true, current: activeStep === i }} data-step={i}>
					<span>{step.period}</span>
					<h3>{step.title}</h3>
					<p>{step.text}</p>
				</article>
			{/each}
		</div>
	</div>

	<p class="source">
		Kilde:
		<a href="https://www.ssb.no/statbank/table/07221"> SSB, tabell 07221 </a>. Prisindeks for brukte
		boliger, 2015 = 100.
	</p>
</section>

<style>
	.timeline {
		width: 100%;
		max-width: 1200px;
		min-width: 0;
		margin: auto;
		padding: 100px 24px;
	}

	header {
		max-width: 800px;
		margin-bottom: 64px;
	}

	h2 {
		font-family: Georgia, serif;
		font-size: clamp(36px, 5vw, 56px);
		font-weight: 400;
		letter-spacing: -0.03em;
		overflow-wrap: anywhere;
	}

	p {
		font-size: 18px;
		line-height: 1.7;
	}

	.story-grid {
		display: grid;
		grid-template-columns: minmax(0, 1.6fr) minmax(0, 1fr);
		gap: 64px;
		align-items: start;
	}

	.visual {
		position: sticky;
		top: 10vh;
		width: 100%;
		min-width: 0;
		background: #f5f2eb;
	}

	.period {
		font-family: Georgia, serif;
		font-size: clamp(28px, 4vw, 48px);
		color: #a96539;
		margin-bottom: 16px;
	}

	.controls {
		display: flex;
		flex-wrap: wrap;
		gap: 8px;
		margin-bottom: 24px;
	}

	button {
		padding: 8px 14px;
		min-height: 44px;
		border: 1px solid #172c26;
		border-radius: 30px;
		background: transparent;
		color: #172c26;
		cursor: pointer;
	}

	button.active {
		background: #172c26;
		color: white;
	}

	.chart-container {
		position: relative;
		width: 100%;
		max-width: 100%;
		min-width: 0;
		height: 380px;
	}

	canvas {
		display: block;
		max-width: 100%;
	}

	.steps {
		min-width: 0;
	}

	.step {
		min-height: 65vh;
		display: flex;
		flex-direction: column;
		justify-content: center;
		opacity: 0.75;
		transition: opacity 300ms;
	}

	.step.current {
		opacity: 1;
	}

	.step span {
		color: #a96539;
		font-size: 16px;
	}

	h3 {
		font-family: Georgia, serif;
		font-size: 36px;
		font-weight: 400;
		margin: 16px 0;
	}

	.source {
		font-size: 12px;
		color: #686e68;
	}

	a {
		color: inherit;
	}

	@media (max-width: 768px) {
		.timeline {
			padding: 48px 20px;
		}

		header {
			margin-bottom: 32px;
		}

		.story-grid {
			display: block;
		}

		.visual {
			top: 0;
			z-index: 2;
			padding: 12px 0;
		}

		.period {
			font-size: 26px;
			margin-bottom: 8px;
		}

		.controls {
			gap: 6px;
			margin-bottom: 12px;
		}

		button {
			font-size: 12px;
			padding: 8px 11px;
		}

		.chart-container {
			height: clamp(160px, 30svh, 220px);
		}

		.step {
			min-height: 65svh;
		}

		h3 {
			font-size: 30px;
		}

		p {
			font-size: 16px;
		}
	}

	@media (prefers-reduced-motion: reduce) {
		.step {
			transition: none;
		}
	}
</style>
