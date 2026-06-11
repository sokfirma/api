# sokfirma.no Public API

REST-API for norske selskapsdata — selskaper, roller, regnskap, aksjonærer, konsern, offentlige anbud, stillingsannonser og mer.

**Base-URL:** `https://api.sokfirma.no`

API-et er tilgjengelig for [Pro-abonnenter](https://sokfirma.no/priser) (299 kr/mnd).

## Kom i gang

1. Bli Pro-bruker på [sokfirma.no/priser](https://sokfirma.no/priser)
2. Opprett en API-nøkkel på [sokfirma.no/dashboard/api](https://sokfirma.no/dashboard/api)
3. Send nøkkelen som Bearer-token:

```bash
curl https://api.sokfirma.no/company/974442167 \
  -H "Authorization: Bearer sk_api_..."
```

```json
{
  "org_no": "974442167",
  "name": "BOUVET ASA",
  "org_form": "ASA",
  "nace_code": "62.020",
  "municipality": "OSLO",
  "employees": 2358,
  ...
}
```

## Dokumentasjon

| Side | Innhold |
|---|---|
| [Autentisering](autentisering.md) | API-nøkler, Bearer-auth, scopes |
| [Kvoter og grenser](kvoter-og-grenser.md) | Daglig kvote, kostnadsvekter, burst-grense, feilformat |
| [Endepunkter](endepunkter.md) | Komplett referanse over alle endepunkter med parametre |

## Interaktiv dokumentasjon

- **Swagger UI:** [api.sokfirma.no/docs](https://api.sokfirma.no/docs)
- **OpenAPI-spesifikasjon (JSON):** [api.sokfirma.no/openapi.json](https://api.sokfirma.no/openapi.json)

## Hovedtrekk

- **~35 endepunkter** — selskapsoppslag, fritekstsøk, regnskap (inkl. detaljert årsregnskap), roller, aksjonærer, eierskapskjeder, konsern, bransje-/steds-statistikk, offentlig støtte, immaterielle rettigheter, anbud og stillingsannonser.
- **Kvotebasert prising** — 500 vektede kall per dag. Lette oppslag koster 1, tyngre søk koster 3 eller 5. Ingen kredittrekk for API-kall.
- **Kun bufrede data** — API-et svarer fra søkfirmas egen database, uten sanntidskall mot eksterne registre. Svarene er raske og forutsigbare.
- **JSON hele veien** — alle svar er strukturert JSON med eksplisitte modeller.

## MCP-server

Foretrekker du å bruke dataene fra Claude, ChatGPT eller en annen AI-assistent? Se [MCP-dokumentasjonen](../mcp/README.md) — samme data eksponert som 34 MCP-verktøy på `mcp.sokfirma.no`.

## Vilkår og kontakt

- [Vilkår](https://sokfirma.no/vilkar) · [Personvern](https://sokfirma.no/personvern)
- Spørsmål? [sokfirma.no/kontakt](https://sokfirma.no/kontakt)
