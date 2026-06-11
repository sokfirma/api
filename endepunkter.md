# Endepunkt-referanse

[← Tilbake til API-oversikten](README.md)

Alle endepunkter er `GET`, krever [Bearer-autentisering](autentisering.md) og returnerer JSON. **Kost** er kvotevekten per kall (se [Kvoter og grenser](kvoter-og-grenser.md)). `{org_no}` er alltid et 9-sifret organisasjonsnummer.

Interaktiv dokumentasjon med komplette respons-skjemaer: [api.sokfirma.no/docs](https://api.sokfirma.no/docs).

## Meta

| Endepunkt | Kost | Beskrivelse |
|---|---|---|
| `GET /health` | 0 | Helsesjekk |
| `GET /me` | 0 | Plan, scope, dagsforbruk og grenser for nøkkelen din |

## Selskap

| Endepunkt | Kost | Beskrivelse |
|---|---|---|
| `GET /company/{org_no}` | 1 | Selskapsdetaljer — navn, org.form, bransje, adresse, ansatte, statusflagg |
| `GET /company/{org_no}/roles` | 1 | Roller og styre — daglig leder, styremedlemmer, revisor m.m. |
| `GET /company/{org_no}/shareholders` | 1 | Aksjonærliste med eierandeler. Parametre: `year`, `limit` (1–200, default 100), `offset` |
| `GET /company/{org_no}/kunngjoeringer` | 1 | Kunngjøringer — konkursåpning, fusjon, godkjente årsregnskap m.m. |
| `GET /company/{org_no}/fullmakt` | 1 | Signaturrett og prokura |
| `GET /company/{org_no}/konsern` | 1 | Konsernstruktur — morselskap og datterselskaper |
| `GET /company/{org_no}/financials` | 3 | Regnskapstall per år — omsetning, resultat, eiendeler, egenkapital, gjeld |
| `GET /company/{org_no}/annual-accounts` | 3 | Detaljert årsregnskap — komplett resultatregnskap og balanse, linje for linje. Parameter: `year` |
| `GET /company/{org_no}/ownership` | 3 | Eierskapskjede oppover (kontrollerende eiere, >50 %) |
| `GET /company/{org_no}/network` | 3 | Nettverksgraf — personer og relaterte selskaper |
| `GET /company/{org_no}/benchmark` | 3 | Bransjepercentiler — omsetning, marginer, soliditet rangert mot bransjen |
| `GET /company/{org_no}/similar` | 5 | AI-basert likhetssøk — semantisk lignende selskaper. Parameter: `limit` (1–10, default 5) |
| `GET /company/{org_no}/neighbors` | 1 | Selskaper på samme adresse. Parameter: `limit` (1–100, default 50) |
| `GET /company/{org_no}/grants` | 1 | Offentlig støtte — tilskudd, lån, forskningsstøtte, FoU-skattefradrag |
| `GET /company/{org_no}/ip` | 1 | Immaterielle rettigheter — varemerker, patenter, design |
| `GET /company/{org_no}/tenders` | 1 | Anbud organisasjonen har vunnet eller utlyst |
| `GET /company/{org_no}/stillinger` | 1 | Aktive stillingsannonser + aggregater (aktive nå, siste 12 mnd, totalt). Parametre: `limit`, `offset` |

## Søk

| Endepunkt | Kost | Beskrivelse |
|---|---|---|
| `GET /search` | 5 | Fritekstsøk etter selskaper. Parametre: `q` (påkrevd, 2–200 tegn), `kommune`, `nace`, `org_form`, `active_only` (default true), `limit` (1–25), `offset` |
| `GET /search/person` | 5 | Søk etter personer i roller. Parametre: `q` (påkrevd), `limit` (1–25), `offset` |
| `GET /markedsanalyse` | 3 | Filtrert selskapsliste. Parametre: `kommune`, `fylke`, `nace`, `org_form`, `active_only`, `employees_min/max`, `revenue_min/max`, `equity_min/max`, `stiftet_after/before`, `sort_by` (`employees`/`revenue`/…), `sort_order`, `limit` (1–25), `offset` (≤5000) |

## Person

| Endepunkt | Kost | Beskrivelse |
|---|---|---|
| `GET /person/{name}` | 1 | Persondetaljer og roller. Parametre: `birth_year`, `org` (disambiguering ved navnekollisjon) |
| `GET /person/{name}/network` | 5 | Personens nettverk — selskaper og forbindelser. Parametre: `birth_year`, `org` |

## Feeds

| Endepunkt | Kost | Beskrivelse |
|---|---|---|
| `GET /feeds/nyregistrerte` | 1 | Nyregistrerte selskaper. Parametre: `days` (1–90, default 30), `limit` (1–50), `offset` |
| `GET /feeds/konkurser` | 1 | Konkurser. Parametre: `days` (1–90), `limit`, `offset` |
| `GET /feeds/endringer` | 1 | Siste endringer i selskaper. Parametre: `days` (1–90, default 7), `limit`, `offset`, `change_type` |

## Statistikk og bransjer

| Endepunkt | Kost | Beskrivelse |
|---|---|---|
| `GET /industries/divisions` | 1 | Alle 87 2-sifrede NACE-divisjoner med antall selskaper |
| `GET /industries/divisions/{division}/classes` | 1 | NACE-klasser (4–5 siffer) innenfor en divisjon |
| `GET /stats/bransje/{nace}` | 1 | Bransjestatistikk for en NACE-kode |
| `GET /stats/sted/{kommune}` | 1 | Kommunestatistikk |
| `GET /stats/fylke/{fylke}` | 1 | Fylkesstatistikk + topprangering. Parametre: `limit` (1–50), `offset`, `sort_by` (`revenue`/`employees`) |

## Anbud

| Endepunkt | Kost | Beskrivelse |
|---|---|---|
| `GET /tenders` | 5 | Fullt anbudssøk. Parametre: `q`, `status` (kommaseparert: `ACTIVE,AWARDED,EXPIRED,CANCELLED`), `cpv` (prefiks), `nuts`, `publication_from/to`, `min_value`, `max_value`, `sort` (default `publication_desc`), `limit` (1–100), `offset` |
| `GET /tenders/active` | 3 | Aktive anbud (frist ikke passert), nærmeste frist først. Parametre: `q`, `cpv`, `nuts`, `buyer` (org.nr), `min_value`, `sort`, `limit`, `offset` |
| `GET /tenders/{notice_id}` | 1 | Fullt anbudsdetalj — kjøper, vinnere, underleverandører, CPV-koder, datoer |

## Stillingsannonser

| Endepunkt | Kost | Beskrivelse |
|---|---|---|
| `GET /stillinger` | 3 | Søk i aktive stillingsannonser. Parametre: `q`, `kommune`, `fylke`, `occupation`, `sort` (default `published_desc`), `limit` (1–100), `offset`. Kontaktinformasjon er aldri inkludert |

## Eksempler

Hent regnskapstall:

```bash
curl "https://api.sokfirma.no/company/974442167/financials" \
  -H "Authorization: Bearer sk_api_..."
```

Finn aktive anbud innen IT-tjenester (CPV 72):

```bash
curl "https://api.sokfirma.no/tenders/active?cpv=72&limit=10" \
  -H "Authorization: Bearer sk_api_..."
```

Selskaper i Stavanger med 10–50 ansatte, sortert på omsetning:

```bash
curl "https://api.sokfirma.no/markedsanalyse?kommune=STAVANGER&employees_min=10&employees_max=50&sort_by=revenue" \
  -H "Authorization: Bearer sk_api_..."
```
