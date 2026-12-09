# Historique des versions du contrat

## [0.8.0] · 2026-12-09 · brouillon
- Minimum de commande et frais de port appliqués à la commande, et non plus à l'article (DC-0006, revue des ADR du 09/12). Nouveaux champs fournisseur `minimumOrderExclTax` et `shippingFeeExclTax` ; `freeShippingThresholdExclTax` porte sur le montant des lignes.
- `Tariff.minimumOrder` supprimé. Changement non compatible, avant la 1.0.0.
- `OrderRequest.shippingFeeExclTax` obligatoire, vérifié par NoCode ; `Order.totalExclTax` = lignes + frais de port.
- `POST /orders` : refus d'une commande sous le minimum de la centrale (nouveau code d'erreur `ORDER_BELOW_MINIMUM`), d'un prix de ligne ou de frais de port différents du référentiel.
- `simulateur.yaml` passe en 0.8.0 sans autre changement.

## [0.7.0] · 2026-12-09 · brouillon
- Le simulateur de centrales est développé par NoCode (DC-0005, arbitrage des encadrants du 09/12). `simulateur.yaml` est maintenu par NoCode et donné pour information ; seul `openapi.yaml` engage les deux équipes.
- Nouveau webhook `transportEvent` dans `openapi.yaml` (simulateur NoCode → API Tech Lead) : confirmée, rupture, expédiée, retard, annulée. Signature HMAC comme `newTariff`, secret propre, idempotent sur `eventId`.
- Nouveaux schémas `TransportEvent`, `SupplierOrderLine` et `Parcel` : chaque colis expédié porte son article, son conditionnement, sa quantité, son lot et le contenu de son QR code (`BDR|commande|colis|article|conditionnement|quantité|lot`), lisible sans réseau à la réception.
- `simulateur.yaml` : le webhook renvoie à celui d'`openapi.yaml`, la clé du simulateur est créée et gardée par NoCode.

## [0.6.0] · 2026-12-08 · brouillon
- API du simulateur de centrales (DC-0004), dans un fichier à part : `simulateur.yaml`. n8n y transmet la commande reçue sur `POST /orders`, avec le même corps : `POST /suppliers/{supplierId}/orders` (accusé de réception, idempotent, 503 avec Retry-After si la centrale est indisponible), `GET /suppliers/{supplierId}/orders/{orderId}`, `GET /suppliers/{supplierId}/catalog`. Webhook `transportEvent` interne à Tech Lead, documenté pour information.
- `GET /forecasts` : paramètre `granularity` (week ou month, month par défaut), ajout compatible.
- Code d'erreur `SERVICE_UNAVAILABLE` (503), ajout compatible.

## [0.5.0] · 2026-12-08 · brouillon
- Rôles validés avec le référent (DC-0003) : Tech Lead choisit l'offre et crée les commandes, une par centrale ; NoCode les transmet à la centrale par n8n.
- Nouveaux endpoints : `POST /orders` et `GET /orders/{orderId}` (API NoCode), `GET /forecasts` sur 24 mois au plus (API Tech Lead).
- Nouveau webhook `deliveryUpdated` (Tech Lead → NoCode) : livrée, partielle, en retard. Même signature HMAC que `newTariff`, secret distinct.
- Article sans `supplierId` : plusieurs centrales peuvent vendre le même article, chacune avec son tarif. Changement non compatible, avant la 1.0.0.
- Webhooks en camelCase : `newTariff` reçu sur `/webhooks/newTariff`.
- Code d'erreur `CONFLICT` (409) pour une commande renvoyée avec un contenu différent.

## [0.4.0] · 2026-12-08 · brouillon
- Référentiel NoCode complété (DC-0002) : nouvel endpoint /breweries (brasseries adhérentes) et /articles (unité de base, conditionnements avec code-barres, catégorie, fournisseur).
- Fournisseurs : franco de port et délai de livraison.
- Tarifs : prix par conditionnement (packagingId), paliers `minQuantity` + prix, minimum de commande en quantité avec son unité. Changements non compatibles assumés avant la 1.0.0 : `tiers[].fromQuantity` devient `minQuantity`, `minimumOrder` devient un objet, `unit` est remplacé par `packagingId`.
- Paramètre `updatedSince` et champ `updatedAt` sur /breweries, /suppliers, /articles et /tariffs, pour la copie de nuit.
- Webhook newTariff signé en HMAC-SHA256 (en-têtes X-Signature et X-Timestamp), reçu sur l'API Tech Lead, 3 nouvelles tentatives en cas d'échec.
- Même format d'erreur partout (codes INVALID_PARAMETER, UNAUTHORIZED, NOT_FOUND, INTERNAL_ERROR), même pagination, réponses 400 sur les endpoints du référentiel.

## [0.3.0] · 2026-12-05 · brouillon
- Endpoints Tech Lead complétés (DC-0001) : /stocks et /consumptions par brasserie ou consolidés pour le réseau (paramètre `scope`), filtres `breweryId` et `articleId`, pagination ; /deliveries/reliability avec filtre `supplierId`, taux de livraisons incomplètes et définitions du retard et de la conformité.
- Réponses 400, 401 et 404 sur ces trois endpoints.
- Adresse de l'API Tech Lead : Firebase à Stockholm (europe-north2).

## [0.2.0] · 2026-11-24 · brouillon
- Endpoint Supabase renseigné : `https://plghltdifavegrxdeons.supabase.co/functions/v1`.
- Anglicisation des chemins (`/suppliers`, `/tariffs`, `/stocks`, `/consumptions`, `/deliveries/reliability`), du webhook `newTariff`, des `operationId`, des paramètres de requête, des champs, des schémas et des réponses.

## [0.1.0] · 2026-10-14 · brouillon
- Première ébauche : fournisseurs, tarifs, stocks, consommations, fiabilité des livraisons, webhook nouveauTarif.
