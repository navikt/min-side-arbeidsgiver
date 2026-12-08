# Frontend for Min side – arbeidsgiver 

Min side – arbeidsgiver er en samleside for digitale tjenester for arbeidsgivere som Nav har laget. Hensikten med siden er å gjøre det enklere for arbeidsgivere å finne frem til tjenster de har tilgang til.

## Komme i gang

Min side – Arbeidsgiver har mange integrasjoner, ved lokal kjøring mocker vi alle i express-serveren

Prosjektet bruker pnpm. Versjonen er låst i `packageManager` i begge `package.json`-filene.
Rotprosjektet og `server/` har separate låsefiler og installeres hver for seg.

Registryet for `@navikt` står i `pnpm-workspace.yaml`, én i rotmappen og én i `server/`.
Sett opp tilgang til GitHub Packages i `~/.npmrc` på maskina di. Ikke legg tokens i repoet.

- Installer avhengigheter i hovedmappen og i `./server/`
```bash
pnpm install --frozen-lockfile
pnpm --dir server install --frozen-lockfile
```
- Start BFF-serveren
```bash
pnpm --dir server start
```
- Start frontend
```bash
pnpm dev
```

## Bygge frontend
```bash
pnpm install --frozen-lockfile
pnpm run build
```
---

## Henvendelser
Spørsmål knyttet til koden eller prosjektet kan opprettes som github issues.
Eller for genereller spørsmål sjekk commit log for personer som aktivt jobber med koden.

## For NAV-ansatte

Interne henvendelser kan sendes via Slack i kanalen #arbeidsgiver-min-side-arbeidsgiver.

### Lenker til applikasjon

| miljø         | url                                                                            |
|---------------|--------------------------------------------------------------------------------|
| dev           | https://arbeidsgiver.intern.dev.nav.no/min-side-arbeidsgiver (med naisdevice)  |
| dev (ekstern) | https://arbeidsgiver.ekstern.dev.nav.no/min-side-arbeidsgiver (ekstern)        |
| prod          | https://arbeidsgiver.nav.no/min-side-arbeidsgiver/                             |
| dev-lik-demo  | https://arbeidsgiver-dev-like.ansatt.dev.nav.no/min-side-arbeidsgiver          |
| prod-lik-demo | https://arbeidsgiver.ansatt.dev.nav.no/min-side-arbeidsgiver                   |
| logs          | https://logs.adeo.no/app/dashboards#/view/754c72d0-76d8-11eb-90cb-7315dfb7dea6 |
