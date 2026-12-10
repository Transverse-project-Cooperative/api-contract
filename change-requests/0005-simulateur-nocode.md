# DC-0005 · Simulateur de centrales développé par NoCode

- **Demandeur** : équipe Tech Lead, Simon Dousset
- **Date** : 2026-12-09
- **Version actuelle → nouvelle version** : 0.6.0 → 0.7.0
- **Statut** : proposée

## Motif
Le 09/12, les encadrants ont confirmé que le simulateur de centrales est développé par NoCode, et non par Tech Lead comme le prévoyaient la note de cadrage et la DC-0004. Tech Lead garde le suivi des livraisons et la réception scannée en brasserie : il a besoin des événements de transport du simulateur et du contenu des colis.

## Changement demandé
- **`openapi.yaml`** : nouveau webhook `transportEvent`, émis par le simulateur NoCode et reçu sur `POST {API Tech Lead}/webhooks/transportEvent`.
  - Types : `confirmed`, `out_of_stock`, `shipped`, `delayed`, `cancelled`.
  - Signature HMAC-SHA256 comme `newTariff` (X-Signature, X-Timestamp, 5 minutes au plus), avec un secret propre choisi par Tech Lead.
  - Idempotent sur `eventId`, 3 nouvelles tentatives (1, 5 et 30 minutes).
- **Colis** (`Parcel`) : pour `shipped`, chaque colis donne son article, son conditionnement, sa quantité, son numéro de lot, une date de durabilité minimale facultative, et le contenu de son QR code : `BDR|{orderId}|{parcelId}|{articleId}|{packagingId}|{quantity}|{lotNumber}`. Le QR code se lit sans réseau, ce qui permet la réception hors-ligne.
- **`simulateur.yaml`** : maintenu par NoCode, donné pour information. Son webhook renvoie à celui d'`openapi.yaml`, sa clé est créée et gardée par NoCode.

## Changements non compatibles
Aucun pour NoCode. Le webhook était déjà documenté dans `simulateur.yaml` ; il passe dans le contrat commun avec le contenu des colis en plus.

## Données exposées
Aucune donnée personnelle. Un secret de signature de plus, partagé entre le simulateur NoCode et Tech Lead, échangé en privé, jamais dans le dépôt.

## Impact
- Côté NoCode : développer et héberger le simulateur selon `simulateur.yaml` ; émettre `transportEvent` signé vers l'API Tech Lead ; générer un QR code par colis au format ci-dessus.
- Côté Tech Lead : recevoir `transportEvent`, mettre à jour la commande, en déduire `deliveryUpdated` ; lire les QR codes à la réception ; plus de simulateur à développer.
- Mocks à mettre à jour : oui, le mock principal expose le webhook ; le mock du simulateur (port 4011) reste disponible pour NoCode.

## Décision
- Référent technique : accepte / refuse, date
- Référent produit : accepte / refuse, date
- Raison si refus :
