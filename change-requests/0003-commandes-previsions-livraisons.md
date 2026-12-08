# DC-0003 · Commandes par centrale, prévisions, livraisons, articles multi-fournisseurs

- **Demandeur** : équipe NoCode, suite aux réponses du référent du 08/12
- **Date** : 2026-12-08
- **Version actuelle → nouvelle version** : 0.4.0 → 0.5.0
- **Statut** : proposée

## Motif
Le référent a tranché le 08/12 :
- NoCode demande les tarifs aux centrales et remplit le référentiel ;
- Tech Lead choisit la meilleure offre dans le référentiel et crée les commandes, une par centrale ;
- NoCode transmet chaque commande à la centrale par n8n (e-mail ou API), le simulateur Tech Lead jouant les centrales ;
- Tech Lead renvoie à NoCode l'état des livraisons (livrée, partielle, en retard) et les statistiques utiles aux négociations ;
- une prévision par brasserie, pour le réseau et par article est nécessaire pour négocier ;
- une brasserie adhérente partage ses stocks et consommations, c'est une condition de l'adhésion.

Le contrat 0.4.0 ne permettait ni de passer une commande, ni de comparer deux centrales pour le même article (un article n'avait qu'un fournisseur).

## Changement demandé
- **Article** : suppression de `supplierId`. Le fournisseur est porté par chaque tarif ; pour comparer : `/tariffs?articleId=...`.
- **`POST /orders`** (API NoCode) : une commande par centrale, lignes rattachées à un tarif, livraison à la coopérative ou à une brasserie. Idempotente sur `id` (200 si déjà reçue, 409 si contenu différent). NoCode vérifie tarif, fournisseur, prix et minimum de commande.
- **`GET /orders/{orderId}`** : statut de transmission (`received`, `sent_to_supplier`, `failed`).
- **`GET /forecasts`** (API Tech Lead) : consommation prévue par mois, `scope` réseau ou brasserie, filtre article, horizon jusqu'à 24 mois.
- **Webhook `deliveryUpdated`** (Tech Lead → NoCode) : état d'une livraison et quantités reçues, signé comme `newTariff` avec un secret distinct.
- **camelCase** : `newTariff` est reçu sur `/webhooks/newTariff`.
- **Erreurs** : ajout du code `CONFLICT`.

## Changements non compatibles
`Article.supplierId` disparaît, acceptable avant la 1.0.0 co-signée en J3.

## Données exposées
Aucune donnée personnelle. Les secrets restent hors du contrat et sont échangés en privé.

## Impact
- Côté NoCode : table et Edge Function des commandes, workflow n8n de transmission à la centrale (avec relances et suivi du statut), réception signée de `deliveryUpdated`, lecture de `/forecasts` pour les appels d'offres.
- Côté Tech Lead : choix de l'offre à partir de `/tariffs?articleId`, envoi des commandes, endpoint `/forecasts`, émission de `deliveryUpdated`, réception de `newTariff` sur le nouveau chemin.
- Mocks à mettre à jour : oui (Prism relit le contrat, rien à coder).

## Décision
- Référent technique : accepte / refuse, date
- Référent produit : accepte / refuse, date
- Raison si refus :
