# Autentisering

[← Tilbake til API-oversikten](README.md)

## API-nøkler

Alle kall til `api.sokfirma.no` krever en API-nøkkel sendt som Bearer-token:

```
Authorization: Bearer sk_api_...
```

Nøkler opprettes og administreres på [sokfirma.no/dashboard/api](https://sokfirma.no/dashboard/api). Du kan ha inntil **5 aktive nøkler** samtidig.

> **Viktig:** Nøkkelen vises kun **én gang** ved opprettelse. Lagre den et trygt sted (f.eks. en secrets manager). Mister du den, opprett en ny og slett den gamle.

## Scopes — API vs. MCP

Det finnes to nøkkeltyper med hvert sitt prefiks:

| Prefiks | Scope | Brukes mot |
|---|---|---|
| `sk_api_...` | REST-API | `api.sokfirma.no` |
| `sk_mcp_...` | MCP | `mcp.sokfirma.no` |

Scopene er adskilt: en MCP-nøkkel avvises på REST-API-et og omvendt. Begge teller mot den samme daglige kvoten.

## Krav

- **Pro-abonnement** — API-tilgang følger med [Pro](https://sokfirma.no/priser). Uten aktivt abonnement avvises kallene med `403`.
- **HTTPS** — alle kall går over TLS.

## Sikkerhetsråd

- Ikke legg nøkkelen i klientside-kode (nettleser, mobilapp) — den vil lekke. Kall API-et fra din egen server.
- Ikke sjekk nøkkelen inn i versjonskontroll. Bruk miljøvariabler.
- Roter nøkler ved mistanke om lekkasje: opprett ny i dashbordet, bytt i din kode, slett den gamle.

## Sjekk nøkkelstatus

`GET /me` er gratis (koster 0 kvote) og returnerer plan, scope, dagsforbruk og grenser:

```bash
curl https://api.sokfirma.no/me -H "Authorization: Bearer sk_api_..."
```

```json
{
  "plan": "pro",
  "scope": "api",
  "key_prefix": "sk_api_AbC...",
  "daily_used": 42,
  "daily_limit": 500,
  "burst_per_second": 5
}
```
