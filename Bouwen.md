## Atomic componenten

Ik heb voor deze opdracht voor het eerst volledig zelfstandig atomic gewerkt. Dit was een positieve ervaring, omdat ik nu echt inzie hoe efficiënt je websites in elkaar kan zetten als je een eigen component library hebt. 

### Componenten inladen

``` javascript

// Hier export je alle atoms ----------------------------------------------------------------------------------------------------------------
// Hier export je alle atoms ----------------------------------------------------------------------------------------------------------------
// Hier export je alle atoms ----------------------------------------------------------------------------------------------------------------

export { default as CardLink } from "./atoms/card-link.svelte";
export { default as Header } from "./atoms/header.svelte";

// Hier export je alle molecules ------------------------------------------------------------------------------------------------------------
// Hier export je alle molecules ------------------------------------------------------------------------------------------------------------
// Hier export je alle molecules ------------------------------------------------------------------------------------------------------------

export { default as Card } from "./molecules/card.svelte";
export { default as Detail } from "./molecules/detail.svelte";

```

### Voorbeeld van een card molecule met daarin een link(button) atom

``` svelte

<script>

    export let cardImage
    export let cardDate
    export let cardTitle
    export let cardText
    import {CardLink} from '$lib/index.js'
    export let cardLink2

</script>

<section>

    <img src={cardImage} height="1000px" width="1000px" alt="{cardTitle}" loading="lazy"/>
    <time datetime={cardDate}>{cardDate}</time>
    <h2>{cardTitle}</h2>
    <p>{cardText}</p>

    <CardLink
    cardLink={cardLink2}/>

</section>

<style>

section{
        display: flex;
        flex-direction: column;
        background: var(--secondary-background-color);
        border-radius: 1rem;
        height: fit-content;
        width: fit-content;
        margin: 1.25rem 0;
    }

p{
    max-width: 18rem;
}

section > *:not(img){
    padding: 0.25rem 1rem;
}

img{
    height: 12.5rem;
    width: 20rem;
    border-radius: 1rem;
}

</style>

```
