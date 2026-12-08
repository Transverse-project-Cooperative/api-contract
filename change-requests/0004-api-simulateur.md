# DC-0004 · API du simulateur de centrales, prévisions par semaine

- **Demandeur** : équipe Tech Lead, Simon Dousset
- **Date** : 2026-12-08
- **Version actuelle → nouvelle version** : 0.5.0 → 0.6.0
- **Statut** : proposée

## Motif
Depuis la DC-0003, NoCode transmet chaque commande à la centrale par n8n, et le simulateur Tech Lead joue les centrales. Le contrat ne disait pas comment n8n appelle le simulateur.
Les profs ont donné l'exemple « 100 tonnes par semaine, faites-nous un prix » : les prévisions doivent aussi exister par semaine, pas seulement par mois.

## Changement demandé
- **Nouveau fichier `simulateur.yaml`** (API Tech Lead, Cloud Run), même version que `openapi.yaml` :
  - `POST /suppliers/{supplierId}/orders` : n8n transmet la commande reçue sur `POST /orders`, avec le même corps, sans le modifier. Accusé de réception 202. Idempotent sur `id` (200 si déjà reçue, 409 si contenu différent). 400 si le `supplierId` du corps n'est pas celui de l'adresse. 503 avec `Retry-After` si la centrale est indisponible (simulé).
  - `GET /suppliers/{supplierId}/orders/{orderId}` : état chez la centrale (accusée, confirmée, expédiée, annulée), quantités confirmées et expédiées.
  - `GET /suppliers/{supplierId}/catalog` : catalogue et prix de la centrale, repris du référentiel négocié.
  - Webhook `transportEvent` (simulateur → API Tech Lead) : confirmée, rupture, expédiée avec QR codes, retard, annulée. Interne à Tech Lead, documenté pour information : NoCode reçoit l'état des livraisons par `deliveryUpdated`.
- **`GET /forecasts`** : paramètre `granularity` (`week` ou `month`, `month` par défaut).
- **Erreurs** : ajout du code `SERVICE_UNAVAILABLE`.

## Changements non compatibles
Aucun.

## Données exposées
Aucune donnée personnelle. Une clé d'API de plus, pour que n8n appelle le simulateur : créée par Tech Lead, échangée en privé, jamais dans le dépôt.

## Impact
- Côté NoCode : dans le workflow n8n de transmission, appeler `POST /suppliers/{supplierId}/orders` du simulateur avec le corps reçu ; réessayer après `Retry-After` sur 503 ; passer la commande en `sent_to_supplier` à l'accusé de réception, en `failed` après les relances.
- Côté Tech Lead : développer le simulateur (Cloud Run), recevoir `transportEvent`, en déduire `deliveryUpdated` ; ajouter la semaine aux prévisions.
- Mocks à mettre à jour : oui, second mock Prism sur le port 4011 (voir README).

## Décision
- Référent technique : accepte / refuse, date
- Référent produit : accepte / refuse, date
- Raison si refus :
