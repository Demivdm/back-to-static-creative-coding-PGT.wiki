# Bouwen creative spike 2

```js
<script>
  import { onMount } from "svelte";

  // scrollpositie staat standaard op 0
  let scrollPosition = 0;
  // variabele aangemaakt voor scrollarea, de div is gebind waardoor ik er een variabele van kan maken
  let scrollArea;
  // de functie voor het togglen van de knop staat standaard uit.
  let isRidiculous = false;

  // onmount betekent dat de volgende functies pas gestart worden wanneer het component is ingeladen
  onMount(() => {
    // als scrollArea bestaan voer dan de volgende functie uit
    if (scrollArea) {
      // scroll is een standaard event listener
      // () => is de arrow function syntax van javascript
      // tussen de haakjes zou een parameter kunnen staan

      // hieronder staat de lange manier om het uit te schrijven
      //       scrollArea.addEventListener("scroll", function() {
      //   scrollPosition = scrollArea.scrollTop;
      // });
      scrollArea.addEventListener("scroll", () => {
        // deze lijn code neemt de waarde van de variabele van scrollpostion aan (dat is in dit geval 0)
        // daarna wordt de scrollpositie van scrollArea overgenomen en er word gekeken hoe ver er is gescrollt vanaf de bovenkant
        // en nu wordt scrollposition geupdate tegelijkertijd met de huidige positie van de scrollbar
        //  scrollTop is een property die kijkt hoeveel er verticaal is gescrollt
        scrollPosition = scrollArea.scrollTop;
      });
    }
  });

   $ declareert een reactief element, een reacief element is een element dat automatisch update wanneer de variabele veranderen. Wanneer de scrollpositie veranderd worden de styles automatisch aangepast. Backticks om de style binnen het script te defineeren. De eerste scrollposition is voor een negatieve horizontale offset, de tweede scrollposition bepaald de verticale offset. De /2 staat erachter zodat de text shadow iets dichterbij de letters blijft.
Wanneer je 2px veranderd in bijvoorbeeld 10px dan komt de textshadow dichter op de tekst te staan. Transform werkt op dezelfde manier
 
```

 $: textStyle = `
    text-shadow: -${scrollPosition / 2}px ${scrollPosition / 2}px 0 #000000;
    transform: perspective(500px) rotateX(${scrollPosition / 5}deg);
  `;

```

  // variable om te toggelen wordt aangemaakt
  const toggleRidiculous = () => {
    // ! betekent niet
    // dit statement veranderd de staat van de variabele isRidiculious
    // wanneer deze op true staat wordt ie naar false getoggelt en visa versa
    isRidiculous = !isRidiculous;
  };
</script>

<!-- bind gebruikt om de div met een variabele op te halen om met js te kunnen manipuleren -->
  <div bind:this={scrollArea} class="scroll-area">
 <h1 style={textStyle} class:ridiculous={isRidiculous}>
      Platform grote thema's
    </h1>
<button on:click={toggleRidiculous}>Make it more ridiculous</button>

```