<script lang="ts">
	import data from './boligdata.json';

	let price = $state(3000000);

	const regions = data.dimension.Region.category.index;
	const quarters = data.size[3];

	function getLatestIndex(region: keyof typeof regions) {
		return data.value[(regions[region] + 1) * quarters - 1];
	}

	function format(amount: number) {
		return Math.round(amount).toLocaleString('nb-NO') + ' kr';
	}

	let trondheim = $derived((price * getLatestIndex('004')) / 100);

	let norway = $derived((price * getLatestIndex('TOTAL')) / 100);

	let oslo = $derived((price * getLatestIndex('001')) / 100);
</script>

<section class="simulator">
	<div class="inner">
		<h2>Tenk deg at du kjøpte bolig i 2015.</h2>

		<p>Hva ville den tilsvare i tredje kvartal 2026, basert på boligprisindeksen?</p>

		<label for="price">Boligpris i 2015</label>

		<div class="selected-price">
			{format(price)}
		</div>

		<input
			id="price"
			type="range"
			min="1000000"
			max="6000000"
			step="250000"
			bind:value={price}
			aria-valuetext={format(price)}
		/>

		<div class="range-labels">
			<span>1 mill.</span>
			<span>6 mill.</span>
		</div>

		<div class="result">
			<span>Trondheim</span>
			<strong>{format(trondheim)}</strong>
		</div>

		<div class="comparisons">
			<div>
				<span>Hele landet</span>
				<strong>{format(norway)}</strong>
			</div>

			<div>
				<span>Oslo/Bærum</span>
				<strong>{format(oslo)}</strong>
			</div>
		</div>

		<p class="difference">
			Forskjellen mellom Trondheim og Oslo/Bærum:
			<strong>{format(oslo - trondheim)}</strong>
		</p>

		<p class="note">
			Illustrativ beregning basert på SSBs prisindeks (2015 = 100). Dette er ikke en individuell
			verdivurdering av en bolig.
		</p>
	</div>
</section>

<style>
	.simulator {
		width: 100%;
		min-width: 0;
		background: #172c26;
		color: #f5f2eb;
		padding: 100px 24px;
	}

	.inner {
		width: 100%;
		max-width: 860px;
		min-width: 0;
		margin: auto;
	}

	h2 {
		font-family: Georgia, serif;
		font-size: clamp(32px, 6vw, 64px);
		font-weight: 400;
		letter-spacing: -0.03em;
		margin-top: 0;
		overflow-wrap: anywhere;
	}

	p {
		font-size: 18px;
		line-height: 1.7;
		max-width: 620px;
		overflow-wrap: anywhere;
	}

	label {
		display: block;
		margin-top: 48px;
		color: #c2cdc5;
	}

	.selected-price {
		font-family: Georgia, serif;
		font-size: clamp(30px, 6vw, 58px);
		margin: 16px 0 24px;
		font-variant-numeric: tabular-nums;
		overflow-wrap: anywhere;
	}

	input[type='range'] {
		display: block;
		width: 100%;
		max-width: 100%;
		min-width: 0;
		height: 32px;
		margin: 0;
		accent-color: #d5a276;
		cursor: pointer;
	}

	.range-labels {
		display: flex;
		justify-content: space-between;
		gap: 8px;
		color: #c2cdc5;
		font-size: 14px;
	}

	.result {
		margin-top: 48px;
		padding: 32px 0;
		border-top: 1px solid #53685e;
		border-bottom: 1px solid #53685e;
	}

	.result strong {
		display: block;
		font-family: Georgia, serif;
		font-size: clamp(32px, 7vw, 76px);
		color: #d5a276;
		font-weight: 400;
		margin-top: 12px;
		overflow-wrap: anywhere;
	}

	.comparisons {
		display: grid;
		grid-template-columns: repeat(2, minmax(0, 1fr));
		gap: 32px;
		margin: 32px 0;
	}

	.comparisons strong {
		display: block;
		font-family: Georgia, serif;
		font-size: clamp(24px, 4vw, 40px);
		font-weight: 400;
		margin-top: 10px;
		overflow-wrap: anywhere;
	}

	.difference {
		padding-top: 24px;
		border-top: 1px solid #53685e;
	}

	.note {
		font-size: 12px;
		color: #c2cdc5;
	}

	@media (max-width: 480px) {
		.simulator {
			padding: 56px 20px;
		}

		.comparisons {
			grid-template-columns: minmax(0, 1fr);
			gap: 24px;
		}

		.result {
			margin-top: 32px;
			padding: 24px 0;
		}

		p {
			font-size: 16px;
		}

		.note {
			font-size: 12px;
		}
	}
</style>
