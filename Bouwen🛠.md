# Bouwen

Voor het bouwen ben ik begonnen met het installeren van Svelte en het impementeren van de statische adapter.

## SSG


SSG staat voor "Statische Sitegeneratie" (Static Site Generation). Het is een methode om websites te bouwen waarbij de webpagina's vooraf worden gegenereerd en opgeslagen als platte HTML-bestanden voordat ze naar een webserver worden gestuurd. In plaats van dynamisch inhoud te genereren bij elke individuele aanvraag, worden de webpagina's van tevoren gemaakt of tijdens het buildproces.

Het voordeel hiervan zou voor ons zijn dat de pagina makkelijk (en goedkoop) gehost kan worden. Aangezien de pagina's vooraf worden gegenereerd en als statische bestanden worden opgeslagen, is de laadtijd over het algemeen snel.

Het nadeel hiervan voor dit project is wanneer nieuwe content wordt toegevoegd, moet de site opnieuw worden gegenereerd voordat de wijzigingen zichtbaar zijn. Dit is voor een gebruiker die een werkvorm wilt uploaden niet handig. Omdat dit specifiek om de creative spike en er geen werkvormen geupload hoeven te worden leek het mij toch leuk om toch SSG uit te proberen. 


## CSS variabele

Ik heb bovenaan mijn styles css variabele toegevoegd, zodat ik minimaal de kleuren hoef te herhalen. Dit zorgt ervoor dat ik de kleuren makkelijk kan aanpassen. 

## DRY (dont't repeat yourself)

Ik heb de code zo semantisch nodig proberen te maken door de juiste tags bij de elementen te gebruiken. Daarnaast heb ik alleen een div gebruikt voor de stage bars en verder niet in de rest van de code.

## Combinatie

Ik heb de bovenstaande principes en conventies gecombineerd doordat ik een goed evenwicht heb gevonden tussen de voordelen van SSG, het gebruik van CSS-variabelen en het streven naar droge code. Hierdoor is mijn code gemakkelijk te onderhouden, is er sprake van goede leesbaarheid en de pagina kan efficient gestijlt worden.

## Errors

Dit is de manier waarop ik in de eerste instantie de adapter had geimplementeerd.

```
import adapter from "@sveltejs/adapter-static";

/** @type {import('@sveltejs/kit').Config} */
const config = {
  kit: {
    adapter: adapter({
      fallback: "404.html",
    }),
    paths: {
      base: process.argv.includes("dev") ? "" : process.env.BASE_PATH,
    },
  },
};

```
Vervolgens kreeg ik deze error
![image](https://github.com/Demivdm/back-to-static-creative-coding-PGT/assets/112861166/b029dc20-71c0-42fe-9fe6-f84498360641)

Toen heb ik naar projecten van andere gekeken om te zien hoe zij de adapter hadden toegevoegd aan Svelte. Hierdoor kwam ik erachter dat ik het path gedeelte uit de tutorial niet perse nodig had.

```
import adapter from "@sveltejs/adapter-auto";

/** @type {import('@sveltejs/kit').Config} */
const config = {
  kit: {
    // adapter-auto only supports some environments, see https://kit.svelte.dev/docs/adapter-auto for a list.
    // If your environment is not supported or you settled on a specific environment, switch out the adapter.
    // See https://kit.svelte.dev/docs/adapters for more information about adapters.
    adapter: adapter(),
  },
};

export default config;

```

### Bronnen

https://kit.svelte.dev/docs/adapter-static