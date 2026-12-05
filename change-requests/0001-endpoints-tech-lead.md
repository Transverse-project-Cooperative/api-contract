# DC-0001 · Compléter les endpoints Tech Lead (stocks, consommations, fiabilité des livraisons)

- **Demandeur** : équipe Tech Lead
- **Date** : 2026-12-05
- **Version actuelle → nouvelle version** : 0.2.0 → 0.3.0
- **Statut** : proposée

## Motif
La note de cadrage demande que le contrat expose les stocks et la consommation par artisan et consolidés pour le réseau (angle B), ainsi que les retards et la conformité des livraisons par fournisseur. Les trois endpoints existaient en ébauche ; il manquait le choix entre détail par brasserie et vue réseau, la pagination, les codes d'erreur et la définition des indicateurs.

## Changement demandé
- /stocks et /consumptions : paramètre scope (network par défaut, ou brewery), filtres breweryId et articleId, pagination.
- /consumptions : détail brassage et pertes, période maximale de 12 mois.
- /deliveries/reliability : filtre supplierId, pagination, période renvoyée, taux de livraisons incomplètes, définition du retard et de la conformité.
- Les trois : réponses 400, 401 et 404 au format d'erreur commun.
- Adresse de l'API Tech Lead : Firebase à Stockholm (europe-north2).

Uniquement des ajouts compatibles : aucun champ existant supprimé ni renommé. Aucune modification des endpoints NoCode.

## Données exposées
Ni donnée personnelle, ni recette, ni prix d'achat propre à une brasserie. Les brasseries et articles sont désignés par les identifiants du référentiel NoCode.

## Impact
- Côté NoCode : lire breweryId et scope pour les tableaux de bord ; rien à changer dans Supabase.
- Côté Tech Lead : implémenter les trois endpoints en lecture seule (Cloud Functions), protégés par clé API.
- Mocks à mettre à jour : oui (Prism relit le contrat, rien à coder).

## Décision
- Référent technique : accepte / refuse, date
- Référent produit : accepte / refuse, date
- Raison si refus :
