
# Boligdrømmen i Trondheim

En interaktiv fortelling om utviklingen i boligmarkedet i Trondheim fra 2015 til 2026.

Prosjektet utforsker hvordan design, frontend-utvikling og åpne data kan kombineres for å gjøre statistikk forståelig og engasjerende.

## Funksjonalitet

- Interaktiv sammenligning av boligprisvekst etter region og boligtype.
- Scrollytelling med dynamisk visualisering av historiske data.
- Interaktiv simulator basert på boligprisindeksen.
- Responsivt, redaksjonelt design.
- Støtte for redusert bevegelse og tastaturnavigasjon.

## Teknologi

- SvelteKit
- Svelte
- TypeScript
- Chart.js
- CSS
- SSB PxWebApi v2

## Datagrunnlag

Dataene kommer fra Statistisk sentralbyrå, tabell 07221.

https://www.ssb.no/statbank/table/07221

Datasettet inneholder 47 kvartaler fra 2015 til tredje kvartal 2026.

Dataene lagres lokalt som JSON-filer for å sikre en stabil og konsistent journalistisk presentasjon.

Beregningene utføres deterministisk i TypeScript.

Prisendringene er nominelle og ikke inflasjonsjusterte. Simulatoren gir en illustrativ beregning, ikke individuell verdivurdering.

## Lokal utvikling

```bash
npm install
npm run dev
```

## Kvalitetskontroll

```bash
npm run check
npm run lint
npm run build
```

## Foto

Daniel Shipilov / Pexels.

https://www.pexels.com/photo/17241175/

## Om prosjektet

Et selvstendig porteføljeprosjekt med fokus på interaktiv historiefortelling, datavisualisering og brukeropplevelse.

Design og utvikling: Katarzyna Bachur.
