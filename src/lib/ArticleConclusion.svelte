<section class="conclusion">
	<h2>Hva forteller tallene oss?</h2>

	<p class="lead">
		Boligprisene i Trondheim har steget betydelig siden 2015, men prisveksten har vært lavere enn i
		Oslo og resten av landet samlet.
	</p>

	<p>
		Utviklingen varierer også mellom ulike boligtyper. En nasjonal boligprisindeks forteller derfor
		ikke hele historien om det lokale boligmarkedet.
	</p>

	<p>
		Lavere prisvekst betyr heller ikke nødvendigvis at det har blitt lettere å kjøpe bolig. Inntekt,
		rentenivå og egenkapital påvirker også hvor tilgjengelig boligmarkedet er.
	</p>

	<details>
		<summary>Om datagrunnlaget og metoden</summary>

		<div class="method">
			<p>
				Datagrunnlaget er hentet fra Statistisk sentralbyrå, tabell 07221: Prisindeks for brukte
				boliger.
			</p>

			<ul>
				<li>Periode: 1. kvartal 2015 – 3. kvartal 2026.</li>
				<li>Basisår: 2015 = 100.</li>
				<li>Tallene er ikke sesongjustert.</li>
				<li>Prisendringene er ikke justert for inflasjon.</li>
				<li>Dataene er hentet via SSBs åpne API.</li>
			</ul>

			<p>
				Indeksen viser generell prisutvikling, ikke faktiske boligpriser eller markedsverdien til en
				bestemt bolig.
			</p>

			<a href="https://www.ssb.no/statbank/table/07221"> Se originaldata hos SSB </a>
		</div>
	</details>

	<footer>
		<strong>Katarzyna Bachur</strong>
		<span>Design, utvikling og datavisualisering</span>

		<p>
			Et selvstendig porteføljeprosjekt innen interaktiv historiefortelling og datajournalistikk.
		</p>
	</footer>
</section>

<style>
	.conclusion {
		max-width: 800px;
		margin: auto;
		padding: 100px 24px 60px;
	}

	h2 {
		font-family: Georgia, serif;
		font-size: clamp(38px, 6vw, 64px);
		font-weight: 400;
		letter-spacing: -0.03em;
	}

	p {
		line-height: 1.8;
		font-size: 18px;
	}

	.lead {
		font-family: Georgia, serif;
		font-size: clamp(24px, 4vw, 32px);
		line-height: 1.5;
	}

	details {
		border-top: 1px solid #c8cac1;
		border-bottom: 1px solid #c8cac1;
		padding: 24px 0;
		margin-top: 48px;
	}

	summary {
		cursor: pointer;
		font-weight: 600;
	}

	.method {
		margin-top: 24px;
	}

	li {
		line-height: 1.8;
		margin-bottom: 8px;
	}

	a {
		color: #172c26;
		text-underline-offset: 4px;
	}

	footer {
		padding-top: 48px;
		margin-top: 48px;
		border-top: 1px solid #c8cac1;
	}

	footer strong {
		display: block;
		font-size: 20px;
		margin-bottom: 8px;
	}

	footer span,
	footer p {
		font-size: 14px;
		color: #686e68;
	}
</style>
