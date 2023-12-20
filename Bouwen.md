## Component maken

Mijn taak was om het checklist component te gaan maken. Om dit component te maken heb ik eerst een [breakdown schets](https://github.com/RickVellingaa/dont-repeat-yourself-component-building-block/wiki/Designen#breakdown-schets) gemaakt waarin ik heb gezet wat voor elementen, CSS en JS ik nodig ga hebben om het element te maken. 

Toen ik dit wist heb ik een component mapje aangemaakt met daarin een bestand genaamd `checklist.svelte`,`toolboard.svelte` en `sidebar.svelte` toen ik die had aangemaakt kon ik in de `+page.svelte` de componenten gaan importeren en aanroepen. Ik heb ook een Toolboard en Sidebar component aangemaakt omdat de Sidebar naast de Checklist moet en ik dit vervolgens zo in het Toolboard component kon zetten.

```html
<script>
    export let data
    import Toolboard from '../lib/components/toolboard.svelte';

    $: principes = data.principes;
    $: principe = data.principe;
    $: url = data.url;
</script>

<Toolboard {principe} {url} {principes} />
```

Door middel van deze regel `<Toolboard {principe} {url} {principes} />` heb ik de data die nodig was in de components meegegeven. Hierrdoor kon ik vervolgens in de checklist de `principe` data gebruiken. 

## Checklist

Voor het checklist was het plan om een `<details>` en `<summary>` element te gebruiken waardoor ik een soort accordion kon maken met daarin de uitleg van de richtlijnen/succescriteria. Dit had ik gedaan op de volgende manier. 

```html
<section>
    <form action="">
        <!-- For each loop voor alle verschillende richtlijnen -->
        {#each principe.richtlijnen as richtlijn}
        <article>
            <div>
                <span>Richtlijn {richtlijn.index}</span>
                <h3>{richtlijn.titel}</h3>
            </div>
            <!-- For each loop voor alle succescriteria in de richtlijnen -->
            {#each richtlijn.succescriteria as succescriterium}
            <details>
                <summary>
                    <label>
                        <div>
                            <span
                                >Criteria {succescriterium.index}
                                ({succescriterium.niveau})</span
                            >
                            <h4>{succescriterium.titel}</h4>
                        </div>
                        <input type="checkbox"
                        checked={checkedSuccescriteria.find((e) => e.id ===
                        succescriterium.id)} />
                    </label>
                </summary>
                <div>{@html richtlijn.uitleg.html}</div>
            </details>
            {/each}
        </article>
        {/each}
    </form>
</section>
```

Ik heb het in een `<form>` moeten zetten aangezien in latere sprints er nog een functie komt waardoor je dus die checks kan opslaan en dit vervolgens wordt opgeslagen in Hygraph. 

## Progressive Enhancement

Voor de progressive enhancement heb ik er eerst voor gezorgt dat alle elementen goed geplaatst waren, daarna heb ik door middel van CSS alles gestijld volgens de huisstijl van Vervoerregio Amsterdam. Toen ik dit had gedaan en alles er eigenlijk goed uitzag wou ik nog een paar extra features toevoegen om het voor de gebruiker wat beter te laten verlopen. Ik heb bijvoorbeeld onderstaande functies toegevoegd waardoor er ten alle tijden maar 1 detail/summary element open blijft staan en je direct naar een detail element scrollt wanneer je dit opent. Ik heb dit gedaan aangezien de gebruiker maar 1 richtlijn/criteria tegelijkertijd kan checken en dus niet teveel informatie tegelijkertijd wil zien.

```js
onMount(() => {
      const detailsElements = document.querySelectorAll('details');
  
      detailsElements.forEach((details) => {
        details.addEventListener('toggle', (event) => {
          if (event.target.open) {
            closeOtherDetails(details);
            scrollToDetails(details);
          }
        });
      });
    });
  
    function closeOtherDetails(currentDetails) {
      const detailsElements = document.querySelectorAll('details');
  
      detailsElements.forEach((details) => {
        if (details !== currentDetails && details.open) {
          details.open = false;
        }
      });
    }
  
    function scrollToDetails(details) {
      details.scrollIntoView({ behavior: 'smooth' });
}
```

## Responsive

Ik heb mijn component responsive gemaakt door middel van Flexbox. Ik heb aan het parent element een `flex-wrap: wrap` gegeven waardoor de sidebar naar onder schiet wanneer het te groot wordt voor de pagina. De grootte van de elementen heb ik aangegeven door middel van `flex-basis` en `flex-grow` waardoor het mijn gewenste layout heeft op de pagina.

## Accessibility 

Voor de accessibility van de website heb ik ervoor gezorgt dat alles goed keyboard accessible was en je goed met tab en shift + tab naar volgende en vorige elementen van de website kan. Ik wil later nog wel even kijken of ik wat `aria-labelledby` kan toevoegen om het nodig meer accessible te maken. Ik heb toen mijn website live stond een [Lighthouse test](https://github.com/RickVellingaa/dont-repeat-yourself-component-building-block/wiki/Testen#lighthouse-test) gedaan om de accessibility te testen en er kwam een score van 100 uit.

## Performance

Voor de performance was er eigenlijk niet iets wat ik hoefte te doen aangezien Sveltekit iets heeft genaamd "Tree shaking" wat er voor zorgt dat ongebruikte code van packages of wat dan ook weg worden gehaald tijdens het bouwen van de app waardoor eigenlijk altijd de performance van een website/app wel goed is. Hierdoor kwam tijdens de [Lighthouse test](https://github.com/RickVellingaa/dont-repeat-yourself-component-building-block/wiki/Testen#lighthouse-test) ook een score van 100 voor de performance. Ook is doormiddel van goede semantische HTML de pagina goed door te tabben. 
