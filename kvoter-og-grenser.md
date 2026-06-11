# Kvoter og grenser

[← Tilbake til API-oversikten](README.md)

## Daglig kvote

Pro-kontoer har **500 vektede kall per dag**. Kvoten deles mellom REST-API og MCP, nullstilles ved midnatt UTC, og trekker **ikke** kreditter — kreditter er forbeholdt premium-leveranser på sokfirma.no (PDF-rapporter, AI-analyser, Excel-eksport, chat).

Hvert endepunkt har en kostnadsvekt:

| Vekt | Kategori | Eksempler |
|---|---|---|
| **1** (lett) | Enkeltoppslag fra database | `/company/{org_no}`, `/company/{org_no}/roles`, `/person/{name}`, `/feeds/*`, `/stats/*`, `/tenders/{id}` |
| **3** (medium) | Tyngre aggregering | `/company/{org_no}/financials`, `/company/{org_no}/annual-accounts`, `/markedsanalyse`, `/company/{org_no}/benchmark`, `/tenders/active`, `/stillinger` |
| **5** (tung) | Fritekstsøk og AI | `/search`, `/search/person`, `/company/{org_no}/similar`, `/person/{name}/network`, `/tenders` |

Full vekt per endepunkt står i [endepunkt-referansen](endepunkter.md). `GET /me` og `GET /health` koster 0.

## Burst-grense

Maks **5 forespørsler per sekund**. Overskrides den, returneres `429 Too Many Requests` — vent litt og prøv igjen (exponential backoff anbefales).

## Kvote-headere

Alle vellykkede svar inkluderer:

| Header | Betydning |
|---|---|
| `X-Quota-Cost` | Hva dette kallet kostet |
| `X-Quota-Used` | Totalt brukt i dag (etter dette kallet) |
| `X-Quota-Limit` | Din daglige grense |
| `X-Quota-Reset` | Tidspunkt (ISO 8601, UTC) kvoten nullstilles |
| `X-Request-ID` | Unik ID for kallet — oppgi denne ved support-henvendelser |

## Feilformat

Alle feil returneres som JSON med en `error`-blokk:

```json
{
  "error": {
    "code": "validation_error",
    "message": "..."
  }
}
```

| HTTP-status | Betyr |
|---|---|
| `400` | Ugyldige parametre (valideringsfeil) |
| `401` | Manglende eller ugyldig API-nøkkel |
| `403` | Nøkkelen mangler riktig scope, eller kontoen er ikke Pro |
| `404` | Ressursen finnes ikke |
| `429` | Daglig kvote brukt opp, eller burst-grense truffet |
| `500` | Intern feil — prøv igjen, og oppgi `X-Request-ID` hvis det vedvarer |

## Gode vaner

- **Cache svarene dine.** Selskapsdata endrer seg sjelden flere ganger om dagen — et lokalt cache-lag med noen timers levetid sparer kvote.
- **Bruk paginering.** Liste-endepunkter tar `limit` + `offset`; hent bare det du trenger.
- **Sjekk `X-Quota-Used`** underveis i batch-jobber så du ikke treffer taket midt i kjøringen.
