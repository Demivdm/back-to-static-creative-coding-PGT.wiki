# Bouwen

Voor het bouwen ben ik begonnen met het installeren van Svelte en het impementeren van de statische adapter.

## SSG

Het voordeel hiervan zou voor ons zijn dat de pagina makkelijk (en goedkoop) gehost kan worden. Aangezien de pagina's vooraf worden gegenereerd en als statische bestanden worden opgeslagen, is de laadtijd over het algemeen snel.

Het nadeel hiervan voor dit project is wanneer nieuwe content wordt toegevoegd, moet de site opnieuw worden gegenereerd voordat de wijzigingen zichtbaar zijn. Dit is voor een gebruiker die een werkvorm wilt uploaden niet handig. Omdat dit specifiek om de creative spike en er geen werkvormen geupload hoeven te worden leek het mij toch leuk om toch SSG uit te proberen. 


## CSS variabele

Ik heb bovenaan mijn styles css variabele toegevoegd, zodat ik minimaal de kleuren hoef te herhalen. Dit zorgt ervoor dat ik de kleuren makkelijk kan aanpassen. 

## DRY (dont't repeat yourself)

Ik heb de code zo semantisch nodig proberen te maken door de juiste tags bij de elementen te gebruiken. Daarnaast heb ik alleen een div gebruikt voor de stage bars en verder niet in de rest van de code.

## Combinatie

Ik heb de bovenstaande principes en conventies gecombineerd doordat ik een goed evenwicht heb gevonden tussen de voordelen van SSG, het gebruik van CSS-variabelen en het streven naar droge code. Hierdoor is mijn code gemakkelijk te onderhouden, is er sprake van goede leesbaarheid en de pagina kan efficient gestijlt worden.

### Bronnen

https://kit.svelte.dev/docs/adapter-static