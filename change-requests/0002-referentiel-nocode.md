# DC-0002 · Compléter le référentiel NoCode (brasseries, articles, fournisseurs, tarifs, webhook)

- **Demandeur** : équipe NoCode, à la demande de l'équipe Tech Lead
- **Date** : 2026-12-08
- **Version actuelle → nouvelle version** : 0.3.0 → 0.4.0
- **Statut** : proposée

## Motif
Pour copier le référentiel chaque nuit et créer les comptes des brasseries, l'équipe Tech Lead a besoin de la liste des brasseries, des articles avec leurs unités, et de tarifs exprimés sans ambiguïté (un prix au sac et une consommation en kilos donnaient un total faux). Voir aussi ADR-0008 du dépôt `platform`.

## Changement demandé
- **/breweries** (nouveau) : id, nom, ville, taille (micro, small, medium), active, date d'adhésion. Une brasserie qui part reste listée avec active=false.
- **/articles** (nouveau, séparé de /tariffs) : unité de base (kg, L, unit), conditionnements (sac de 25 kg, palette…) avec leur contenu dans l'unité de base et leur code-barres, catégorie, fournisseur.
- **Supplier** : franco de port HT (`freeShippingThresholdExclTax`) et délai de livraison en jours.
- **Tariff** : prix par conditionnement (`packagingId`), date d'effet et de fin, paliers (`minQuantity` + prix unitaire), minimum de commande `{ quantity, unit }` (ex. 1 palette, 24 fûts).
- **updatedSince** sur /breweries, /suppliers, /articles et /tariffs, et `updatedAt` sur chaque élément. Avec updatedSince, /tariffs renvoie aussi les tarifs terminés.
- **Webhook newTariff** : reçu sur l'API Tech Lead (`/webhooks/new-tariff`), signé en HMAC-SHA256 avec un secret partagé. Message signé = `X-Timestamp` + `.` + corps brut. Refus au-delà de 5 minutes. 3 nouvelles tentatives côté NoCode (1, 5 et 30 min).
- **Vérifications** : clé X-API-Key sur tous les endpoints, un seul format d'erreur avec des codes en anglais, pagination identique partout (`data` + `pagination` obligatoires).

## Changements non compatibles
Acceptables avant la 1.0.0 co-signée en J3 : `tiers[].fromQuantity` devient `minQuantity`, `minimumOrder` passe d'un nombre à un objet, `unit` du tarif est remplacé par `packagingId`. Personne ne les utilise encore en dehors du mock.

## Données exposées
Aucune donnée personnelle dans le référentiel : ni nom de personne ni e-mail.

## Impact
- Côté NoCode : tables Supabase brasseries, articles et conditionnements, champ updated_at avec index, Edge Functions en lecture seule, workflow n8n de signature et d'envoi du webhook.
- Côté Tech Lead : copie de nuit avec updatedSince, endpoint de réception du webhook avec vérification de la signature, conversion des quantités via `packagings[].quantity`.
- Mocks à mettre à jour : oui (Prism relit le contrat, rien à coder).

## Décision
- Référent technique : accepte / refuse, date
- Référent produit : accepte / refuse, date
- Raison si refus :
