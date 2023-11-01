# Analyseren :chart_with_upwards_trend:

## Opdracht
Kies een andere tech-stack voor het ontwerpen en bouwen van een website voor een opdrachtgever.


## User story
_Bij FDND vinden we het belangrijk dat studenten [framework agnostisch](https://dev.to/stefannieuwenhuis/3-reasons-why-i-went-framework-agnostic-and-why-you-should-do-that-too-2o37) worden opgeleid. Het doel van deze opdracht is om te leren wat de verschillen en overeenkomsten zijn tussen tech-stacks._

## Definition of done
<img width="565" alt="image" src="https://github.com/milanrolie/choices-choices-the-tech-stack/assets/112857190/7ebe5648-9671-4b36-9f46-ce354f75b92f">

## Analyseren

Ik ben begonnen met het doen van onderzoek over welk framework ik wilde gaan gebruiken. Ik heb aan alle docenten gevraagd wat zij zouden kiezen hier heb ik van iedereen verschillende opties gehoord. 

Krijn: AstroJs, 11ty, Enhance 
Joost: Vue of React (niet omdat hij het leuk vindt maar omdat het goed is om de uiterste te leren.)
Justus: Ze zijn allemaal leuk!
Cyd: WordPress CMS

Zelf heb ik veel op internet gekeken naar wat mij leuk leek, omdat ik SvelteKit heel fijn vind wilde ik iets vergelijkbaars proberen. Zo ben ik uiteindelijk uitgekomen op AstroJS. Verder had ik een artikel gelezen waarbij AstroJS gecombineerd werd met het Cosmic CMS, dit wilde ik graag op deze manier ook proberen. 

Ik ben begonnen bij het lezen en volgen van de documentatie van Astro. Hier kwam ik er al snel achter dat ik een goede keuze had gemaakt. 

# Ontwerpen :nail_care:
Deze ontwerpfase is vrij karig, eigenlijk heb ik veel overgenomen van de vorige iteratie van de Plantswap website. Ik heb een aantal aanpassingen gedaan om het design van de website gelijk te trekken met de rest. Hierdoor is de website meer een geheel. 

# Bouwen :construction_worker:

Dit was een nieuw framework voor mij dus moest ik vanaf nul beginnen. Ik heb de documentatie gevolgd en ben mijn eerste pagina op gaan zetten. Ik vond het leuk om weer in een nieuwe omgeving te duiken. De opbouw van een component gaat erg handig, hieronder een voorbeeld van de code:


``` JS
---
import NavDark from "../components/NavDark.astro";
import Layout from "../layouts/Layout.astro";

import Card from "../components/Card.astro";
import { getAllPosts } from "../lib/cosmic";

const data = await getAllPosts();
---

<Layout title="Stekjes">
  <NavDark />

  <section>
    <h1>Alle stekjes</h1>
    <p>
      Heb jij een of meerdere plantenstekjes over en zou je die graag willen
      ruilen voor een nieuwe plantje? Bekijk hieronder ons aanbod.
    </p>

    <div class="card-wrapper">
      {
        data.map((post) => (
          <Card
            title={post.title}
            href={post.slug}
            body={post.metadata.excerpt}
            url={post.metadata.afbeelding.url}
            beschrijving={post.metadata.beschrijving}
          />
        ))
      }
    </div>
  </section>
</Layout>

<style>
  section {
    height: 100vh;
    width: 100%;
    padding: 1em;
  }

  .card-wrapper {
    width: 100%;
    display: flex;
    flex-wrap: wrap;
    gap: 1%;
  }


</style>
```



Hier wordt de data opgehaald van CosmicJS.
``` JS
import { createBucketClient } from '@cosmicjs/sdk'

//Bucket aanmaken
const cosmic = createBucketClient({
  bucketSlug: import.meta.env.PUBLIC_COSMIC_BUCKET_SLUG,
  readKey: import.meta.env.PUBLIC_COSMIC_READ_KEY
})


// Data ophalen
export async function getAllPosts() {
  const data = await cosmic.objects
    .find({
      type: 'posts'
    })
    .props('title,slug,metadata,created_at,url,beschrijving')
  return data.objects
}
```

# Testen :sparkles:




