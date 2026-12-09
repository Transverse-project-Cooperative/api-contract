# Contrat d'interface NoCode × Tech Lead

Contrat d'API au format **OpenAPI 3**, livrable commun du projet transverse, co-signé par les référents des deux équipes au jalon J3.

| Élément | Où |
|---|---|
| Contrat | [`openapi.yaml`](openapi.yaml) |
| API du simulateur de centrales (maintenue par NoCode, pour information) | [`simulateur.yaml`](simulateur.yaml) |
| Historique des versions | [`CHANGELOG.md`](CHANGELOG.md) |
| Demandes de changement | [`change-requests/`](change-requests/) |
| Signatures | [`SIGNATURES.md`](SIGNATURES.md) |

## Règles d'usage
1. La version co-signée en J3 fait foi.
2. Toute évolution passe par une demande de changement écrite (demandeur, motif, impact, nouvelle version), acceptée par les deux référents. Les demandes acceptées **et refusées** sont conservées.
3. Chaque équipe développe contre un mock généré depuis le contrat (ex. `npx @stoplight/prism-cli mock openapi.yaml`).
4. L'API réelle de l'autre équipe est branchée au plus tard en J5.

## Lancer le mock
Le mock répond selon le contrat, avec les exemples qu'il contient. Il faut Node.js.

```bash
npx @stoplight/prism-cli mock openapi.yaml
```

Il écoute sur http://127.0.0.1:4010. Chaque appel doit porter l'en-tête `X-API-Key` (n'importe quelle valeur avec le mock), sinon il répond 401.

```bash
curl -H "X-API-Key: test" "http://127.0.0.1:4010/breweries"
curl -H "X-API-Key: test" "http://127.0.0.1:4010/tariffs?updatedSince=2026-12-07T02:00:00Z"
curl -H "X-API-Key: test" "http://127.0.0.1:4010/stocks?scope=brewery"
curl -H "X-API-Key: test" "http://127.0.0.1:4010/forecasts?scope=network&horizonMonths=24"
curl -H "X-API-Key: test" "http://127.0.0.1:4010/consumptions?from=2026-09-01&to=2026-11-30"
curl -H "X-API-Key: test" "http://127.0.0.1:4010/deliveries/reliability"
```

Mock du simulateur de centrales (utile à NoCode pour tester son workflow n8n), dans un second terminal (port 4011) :

```bash
npx @stoplight/prism-cli mock simulateur.yaml -p 4011
curl -H "X-API-Key: test" "http://127.0.0.1:4011/suppliers/sup-a-vos-malts/catalog"
```

## Versionnement (SemVer)
- **MAJEURE** (2.0.0) : changement cassant (champ supprimé ou renommé, type changé). Préfixe d'URL `/v2`.
- **MINEURE** (1.1.0) : ajout compatible (nouveau champ optionnel, nouvel endpoint).
- **CORRECTIF** (1.0.1) : correction de documentation, sans effet sur le comportement.

## Frontière
Les deux systèmes ne communiquent que par cette API. Aucune écriture directe dans la base de l'autre équipe.
