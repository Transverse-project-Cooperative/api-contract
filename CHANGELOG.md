# Historique des versions du contrat

## [0.3.0] · 2026-12-05 · brouillon
- Endpoints Tech Lead complétés (DC-0001) : /stocks et /consumptions par brasserie ou consolidés pour le réseau (paramètre `scope`), filtres `breweryId` et `articleId`, pagination ; /deliveries/reliability avec filtre `supplierId`, taux de livraisons incomplètes et définitions du retard et de la conformité.
- Réponses 400, 401 et 404 sur ces trois endpoints.
- Adresse de l'API Tech Lead : Firebase à Stockholm (europe-north2).

## [0.2.0] · 2026-11-24 · brouillon
- Endpoint Supabase renseigné : `https://plghltdifavegrxdeons.supabase.co/functions/v1`.
- Anglicisation des chemins (`/suppliers`, `/tariffs`, `/stocks`, `/consumptions`, `/deliveries/reliability`), du webhook `newTariff`, des `operationId`, des paramètres de requête, des champs, des schémas et des réponses.

## [0.1.0] · 2026-10-14 · brouillon
- Première ébauche : fournisseurs, tarifs, stocks, consommations, fiabilité des livraisons, webhook nouveauTarif.
