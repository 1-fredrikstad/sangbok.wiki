For å kunne kjøre en utviklingsinstans av webapplikasjonen så trenger man: Git, Node.js og yarn.

## Steg 1
Klon prosjektet til ønsket lokasjon på PC'en med git

`git clone git@github.com:1-fredrikstad/sangbok.git`

## Steg 2
Åpne to terminaler for å installere dependancies for frontend og cms. Deretter kjør disse kommandoene i hver sin terminal:

`cd frontend && yarn`  
`cd cms && yarn`

## Steg 3
Kjør kommandoen:
`yarn dev`
I begge terminalene

# Tester
For å kjøre ende-til-ende testene. Bruk kommandoen,
`yarn end:test`,
i frontend-mappen.

For å kjøre enhetstestene. Bruk kommandoen,
`yarn unit:test`,
i frontend-mappen.