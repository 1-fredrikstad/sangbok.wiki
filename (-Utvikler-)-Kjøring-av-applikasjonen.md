For å kunne kjøre en utviklingsinstans av webapplikasjonen så trenger man: `Git`, `Node.js` og `yarn`.

## Steg 1
Klon prosjektet til ønsket lokasjon på PC'en med git

```zsh
git clone git@github.com:1-fredrikstad/sangbok.git
```

## Steg 2
Åpne to terminaler for å installere nødvendige pakker for `frontend/` og `CMS/`. Deretter kjør disse kommandoene i hver sin terminal:

```zsh
cd frontend && yarn
```

```zsh
cd cms && yarn
```

## Steg 3
Kjør kommandoen i begge terminalene:

```zsh
yarn dev
```

# Tester
For å kjøre ende-til-ende testene. Bruk kommandoen i `frontend/`-mappen.
```zsh
yarn end:test
```

For å kjøre enhetstestene. Bruk kommandoen i `frontend/`-mappen.
```zsh
yarn unit:test
```