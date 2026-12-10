# DC-0006 · Minimum de commande et frais de port appliqués à la commande

- **Demandeur** : équipe Tech Lead, Simon Dousset
- **Date** : 2026-12-09
- **Version actuelle → nouvelle version** : 0.7.0 → 0.8.0
- **Statut** : proposée

## Motif
Revue des ADR par les encadrants le 09/12 : le minimum de commande et les frais de port d'une centrale s'appliquent à la commande, pas à l'article. En 0.7.0, le minimum est porté par chaque tarif (`Tariff.minimumOrder`) : une commande peut respecter le minimum de chaque article sans respecter celui de la centrale, et les frais de port ne sont décrits nulle part. La plateforme ne peut donc ni calculer le vrai coût d'une commande groupée (ADR-0010) ni refuser côté serveur une commande sous le minimum.

## Changement demandé
- **Fournisseur** (`Supplier`) :
  - nouveau `minimumOrderExclTax` (nombre ou null) : minimum de commande HT de la centrale, comparé au montant de la commande entière (somme des lignes, hors frais de port). Un minimum négocié en palettes ou en colis est converti en montant à la saisie dans le référentiel ;
  - nouveau `shippingFeeExclTax` (nombre ou null) : frais de port HT facturés une fois par commande quand le montant des lignes est sous `freeShippingThresholdExclTax` ;
  - `freeShippingThresholdExclTax` inchangé, sa description précise qu'il s'agit du montant des lignes.
- **Tarif** (`Tariff`) : suppression de `minimumOrder`. Les paliers de prix (`tiers`) restent par article.
- **Commande** (`OrderRequest`) : nouveau champ obligatoire `shippingFeeExclTax`, calculé par Tech Lead, vérifié par NoCode. `Order.totalExclTax` = montant des lignes + frais de port.
- **`POST /orders`** : NoCode refuse (400) une commande dont le montant des lignes est sous le minimum de la centrale (nouveau code `ORDER_BELOW_MINIMUM`), un prix de ligne différent du tarif et de son palier, ou des frais de port différents de ceux du référentiel (`INVALID_PARAMETER`). Tech Lead fait le même contrôle avant l'envoi.
- **`simulateur.yaml`** : seul le numéro de version change. Il reprend `Tariff` et `OrderRequest` d'`openapi.yaml`, les changements s'y appliquent d'eux-mêmes.

## Changements non compatibles
- `Tariff.minimumOrder` disparaît : à retirer de la table des tarifs Supabase et de l'API NoCode.
- `OrderRequest.shippingFeeExclTax` devient obligatoire : une commande sans ce champ est refusée.
Acceptés avant la 1.0.0, comme en 0.4.0 et 0.5.0.

## Données exposées
Aucune donnée personnelle. Deux montants négociés de plus par fournisseur, déjà connus de la coopérative.

## Impact
- Côté NoCode : ajouter le minimum en euros et les frais de port à la fiche fournisseur dans Supabase, les exposer sur `/suppliers`, retirer le minimum des tarifs ; vérifier le minimum, les prix et les frais de port à la réception d'une commande.
- Côté Tech Lead : choisir la centrale sur le coût total de la commande (lignes avec paliers + frais de port) et refuser côté serveur une commande sous le minimum (ADR-0010) ; copie de nuit des deux nouveaux champs fournisseur.
- Mocks à mettre à jour : oui, régénérés depuis `openapi.yaml` (exemples fournisseur et commande).

## Décision
- Référent technique : accepte / refuse, date
- Référent produit : accepte / refuse, date
- Raison si refus :
