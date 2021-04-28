<img align="right" width="50%" src="https://github.com/1-fredrikstad/sangbok/blob/main/assets/wiki/innhold/dashboard.png">

> NB! Denne guiden viser hvordan man redigerer og legger til innhold, når man allerede har en kjørende instans av både frontend og backend gjennom Sanity. Hvis dette ikke er satt opp, sjekk guiden: [[Oppsett av ny organisasjon | (-Organisasjon-)-Oppsett-av-ny-instans]].

For å redigere innholdet i applikasjonen besøker man [https://cms-sangbok.netlify.app/](https://cms-sangbok.netlify.app/). Her skal man logge inn som google-bruker. Kun personer med aktuelle rettigheter, slik som speiderledere eller administratorer, skal ha tilgang til her. Hvis dette er deg. Ta kontakt med din speiderleder for denne informasjonen.
 

Etter å ha logget inn blir man møtt med bildet sett til høyre. Inne på denne siden har man mulighet til å: legge til sanger, redigere sanger, legge til kategorier, redigere kategorier og mulighet til å endre rekkefølgen på sangene som blir vist på frontend. Denne guiden viser hvordan alt dette gjøres i praksis.

## Legge til og redigere sanger

<img align="right" width="50%"  src="https://github.com/1-fredrikstad/sangbok/blob/main/assets/wiki/innhold/ny_sang.png">  

  


For å legge til en sang, trykker man først på 'sang'. Her blir man møtt med en liste over alle sangene som ligger i Sanity sin database. Deretter trykker man på ikonet øverst til høyre, som vist på bildet, hvor man får muligheten til å legge til sangen. 

Her er det bare å fylle ut alle feltene som er relevante for sangen. Slik som tittel, versj og refreng. Formateringen som skrives inn for versjene og refrengene er akkurat sånn det blir fremvist i applikasjonen.

> NB! Nederst på denne siden finner man et felt ved navn Slug. Denne brukes til konverteringen av sangnavn til URL'er. Dette feltet er påbudt og må være unikt. I utgangspunktet trykker man bare generer, også fikser Sanity slug-navnet for deg. Unntaket er hvis tittelen på sangen allerede eksisterer. Da må du selv legge på et tall e.l, som gjør den unik.

For å redigere en sang er det bare å trykke på sangen i den orginale listen.
 
<img  width="50%" align="center" src="https://github.com/1-fredrikstad/sangbok/blob/main/assets/wiki/innhold/slug.png">

## Legge til og redigere kategorier

<img width="50%" align="right" src="https://github.com/1-fredrikstad/sangbok/blob/main/assets/wiki/innhold/kategori.png">

I sterk likhet med forrige seksjon, så trykker man seg først inn på 'kategori'. Her får man en oversikt over allerede eksisterende kategorier, hvor man kan trykke seg inn på én for å redigere den. For å legge til en ny en, trykker man på ikonet øverst til høyre, som vist på bildet.

En sang kan tilhøre en kategori, og velges for sangen under opprettelse. Den tilhørende kategorien blir så fremvist i applikasjonen når en bruker trykker seg inn på sangen.


## Endre rekkefølgen på sanger


<img width="50%" align="right" src="https://github.com/1-fredrikstad/sangbok/blob/main/assets/wiki/innhold/order_documents.png">


Man kan endre rekkefølgen på sangene ved å gå inn på feltet 'Order Documents'. Denne finner man enten på toppen av siden slik som vist på bildet. Eller ved å trykke på burgermenyen øverst til venstre.

Her velger man da typen felt man ønsker å endre rekkefølge på, i dette tilfellet sanger. Da får man en liste over alle sangene som ligger i databasen. Da kan man dra sangene til den posisjonen man ønsker i frontenden, også tar Sanity av seg resten.

> NB! Det kan ta litt tid fra den nye rekkefølgen propagerer fra backend og til frontend. Ved opprettelse av nye sanger og når man endrer på rekkefølgen på flere sanger kjapt etter hverandre, så kan rekkefølgen bli feil. Dette fikses enkelt ved å trykke på 'refresh'-ikonet, som vist på siste bildet. Hvis det da fantes feil i rekkefølgen, vil sangene da ende på korrekt posisjon.


<img width="50%" align="center" src="https://github.com/1-fredrikstad/sangbok/blob/main/assets/wiki/innhold/refresh.png">