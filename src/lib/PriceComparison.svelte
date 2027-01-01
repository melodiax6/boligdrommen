<script lang="ts">
	import data from './comparison-data.json';

	type HousingType = '00' | '01' | '02' | '03';

	let selectedType = $state<HousingType>('00');

	const housingTypes: { value: HousingType; label: string }[] = [
		{ value: '00', label: 'Alle boliger' },
		{ value: '01', label: 'Eneboliger' },
		{ value: '02', label: 'Småhus' },
		{ value: '03', label: 'Blokkleiligheter' }
	];

	const regions = [
		{ code: '001', name: 'Oslo/Bærum' },
		{ code: '002', name: 'Stavanger' },
		{ code: '003', name: 'Bergen' },
		{ code: '004', name: 'Trondheim' },
		{ code: 'TOTAL', name: 'Hele landet' }
	] as const;

	const regionIndex = data.dimension.Region.category.index;
	const housingIndex = data.dimension.Boligtype.category.index;

	function getGrowth(region: keyof typeof regionIndex, housing: HousingType) {
		const index = regionIndex[region] * data.size[1] + housingIndex[housing];

		return data.value[index] - 100;
	}

	function format(value: number) {
		return value.toLocaleString('nb-NO', {
			minimumFractionDigits: 1,
			maximumFractionDigits: 1
		});
	}

	let sortedRegions = $derived(
		regions
			.map((region) => ({
				...region,
				growth: getGrowth(region.code, selectedType)
			}))
			.sort((a, b) => b.growth - a.growth)
	);

	let difference = $derived(getGrowth('TOTAL', selectedType) - getGrowth('004', selectedType));
</script>

<section class="comparison">
	<h2>Trondheim sammenlignet med resten av landet</h2>

	<p>Velg boligtype for å utforske prisutviklingen siden 2015.</p>

	<div class="filters">
		{#each housingTypes as type (type.value)}
			<button
				class={{ active: selectedType === type.value }}
				aria-pressed={selectedType === type.value}
				onclick={() => (selectedType = type.value)}
			>
				{type.label}
			</button>
		{/each}
	</div>

	<div class="chart">
		{#each sortedRegions as region (region.code)}
			<div class="chart-row">
				<span>{region.name}</span>

				<div class="track">
					<div
						class={{
							bar: true,
							highlight: region.code === '004'
						}}
						style:width={`${region.growth}%`}
					></div>
				</div>

				<strong>{format(region.growth)} %</strong>
			</div>
		{/each}
	</div>

	<div class="insight" aria-live="polite">
		{#if difference > 0}
			Prisveksten i Trondheim er
			<strong>{format(difference)} prosentpoeng</strong>
			lavere enn landsgjennomsnittet.
		{:else if difference < 0}
			Prisveksten i Trondheim er
			<strong>
				{format(Math.abs(difference))} prosentpoeng
			</strong>
			høyere enn landsgjennomsnittet.
		{:else}
			Prisveksten i Trondheim er lik landsgjennomsnittet.
		{/if}
	</div>

	<p class="source">
		Kilde:
		<a href="https://www.ssb.no/statbank/table/07221"> SSB, tabell 07221 </a>. Nominell endring fra
		basisnivået i 2015 til tredje kvartal 2026.
	</p>
</section>

<style>
	.comparison {
		width: 100%;
		max-width: 960px;
		min-width: 0;
		margin: auto;
		padding: 80px 24px;
	}

	h2 {
		font-family: Georgia, serif;
		font-size: clamp(30px, 5vw, 48px);
		font-weight: 400;
		overflow-wrap: anywhere;
	}

	.filters {
		display: flex;
		flex-wrap: wrap;
		gap: 10px;
		margin: 32px 0 48px;
	}

	button {
		padding: 12px 20px;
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

	.chart {
		display: grid;
		gap: 24px;
		min-width: 0;
	}

	.chart-row {
		display: grid;
		grid-template-columns: 105px minmax(0, 1fr) 70px;
		align-items: center;
		gap: 12px;
	}

	.track {
		background: #e4e1d9;
		height: 30px;
		min-width: 0;
	}

	.bar {
		height: 100%;
		background: #8a9e94;
		transition: width 600ms ease;
	}

	.highlight {
		background: #a96539;
	}

	.chart-row strong {
		text-align: right;
		font-variant-numeric: tabular-nums;
	}

	.insight {
		margin-top: 40px;
		padding: 20px 0 20px 24px;
		border-left: 3px solid #a96539;
		font-family: Georgia, serif;
		font-size: clamp(22px, 3vw, 30px);
		line-height: 1.5;
	}

	.insight strong {
		color: #a96539;
	}

	.source {
		font-size: 12px;
		color: #686e68;
		margin-top: 32px;
	}

	a {
		color: inherit;
	}

	@media (max-width: 480px) {
		.comparison {
			padding: 48px 20px;
		}

		.chart-row {
			grid-template-columns: 82px minmax(0, 1fr) 60px;
			gap: 8px;
			font-size: 13px;
		}

		button {
			padding: 10px 14px;
			min-height: 44px;
		}

		.track {
			height: 24px;
		}

		.insight {
			padding-left: 16px;
		}
	}

	@media (prefers-reduced-motion: reduce) {
		.bar {
			transition: none;
		}
	}
</style>
