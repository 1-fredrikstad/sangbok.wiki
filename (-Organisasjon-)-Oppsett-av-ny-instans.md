<img align="right" width="50%" src="https://github.com/1-fredrikstad/sangbok/blob/main/assets/wiki/ny_organisasjon/sanityjson.png">

> NB! Denne guiden viser hvordan man setter opp og konfigurerer en egen instans av appen. For at den skal gjøres tilgjengelig på nett er man nødt til å hoste appen og CMS'en selv. Dette kan eksempelvis gjøres på [Netlify](https://netlify.app/).

Sangboken er åpen for alle som ønsker å bruke den. Dersom man ønsker å gjøre endringer i appens utseende og funksjonalitet anbefales det å [forke](https://docs.github.com/en/github/getting-started-with-github/fork-a-repo) repoet først. For å ta den i bruk for egen organisasjon gjøres følgende:

Besøk [https://www.sanity.io/create](https://www.sanity.io/create) og opprett et nytt prosjekt. Når oppsettet er ferdig der, merk deg feltet med *`projectId`*. 

Etter å ha opprettet prosjektet i Sanity, åpner du koden og navigerer til filen som heter [`client.ts`](https://github.com/1-fredrikstad/sangbok/blob/main/frontend/src/services/groq/client.ts). Skriv så inn *`projectId`* og lagre. Naviger så til [`sanity.json`](https://github.com/1-fredrikstad/sangbok/blob/main/cms/sanity.json) og endre *`projectId`* her og. 

Når overnevnte er gjort, er det bare å følge `README.md`-filene i [rotmappen](https://github.com/1-fredrikstad/sangbok/blob/main/README.md), [`frontend/`](https://github.com/1-fredrikstad/sangbok/blob/main/frontend/README.md) og [`CMS/`](https://github.com/1-fredrikstad/sangbok/blob/main/CMS/README.md).

Dersom man ønsker å publisere sin egen versjon av applikasjonen gjennom Netlify, må man oppdatere *`projectId`* i [netlify.toml](https://github.com/1-fredrikstad/sangbok/blob/main/netlify.toml) også.

<img src="https://github.com/1-fredrikstad/sangbok/blob/main/assets/wiki/ny_organisasjon/client-ts.png">


