# VAD Ergo : compte rendu de visite à domicile

Outil mobile pour les ergothérapeutes du SMR (Centre gérontologique du Roussillon, CH de Perpignan) : saisie de la visite à domicile sur téléphone, calculs de passage et de giration avec l’aide technique du patient, photos, export Word.

## Mise en ligne sur GitHub Pages

1. Créer un dépôt (par exemple `vad-ergo`) et y déposer **tout le contenu de ce dossier** : `index.html`, `manifest.webmanifest`, `sw.js`, `icons/`, `README.md`.
2. Dans le dépôt : *Settings > Pages > Source : Deploy from a branch*, branche `main`, dossier `/ (root)`.
3. L’adresse est de la forme `https://<compte>.github.io/vad-ergo/`.
4. Sur le téléphone, ouvrir l’adresse une première fois avec du réseau, puis *Ajouter à l’écran d’accueil* (Safari : bouton Partager ; Chrome : menu ⋮). L’application fonctionne ensuite **hors ligne**, chez le patient.

## Mettre à jour

Après toute modification de `index.html`, changer la ligne `const VERSION = "vad-ergo-v1";` dans `sw.js` (v2, v3…). Les téléphones récupèrent la nouvelle version à l’ouverture suivante avec du réseau.

## Données et confidentialité

- Aucune donnée n’est envoyée : le compte rendu est enregistré dans le navigateur du téléphone (localStorage) et les photos dans IndexedDB.
- « Nouveau compte rendu » efface le compte rendu et ses photos. L’application signale un compte rendu modifié et non exporté.
- Les photos prises depuis l’application sont compressées (1600 px max.). Le consentement oral de l’occupant est demandé avant la première photo et tracé dans le compte rendu.
- Point à valider avec le DPO et la DSI du CH avant un usage réel : stockage sur téléphone (personnel ou professionnel), transfert du fichier Word vers le dossier patient, hébergement sur un compte GitHub.

## Méthode de calcul

| Contrôle | Règle appliquée | Source |
|---|---|---|
| Passage de face | largeur hors tout de l’aide + 10 cm (fauteuil autopropulsé) ou + 5 cm | marge pratique, cohérente avec la table ci-dessous |
| Virage couloir → porte, fauteuil | couloir 90 / porte 80, 105 / 77,5, 120 / 75 cm pour un fauteuil standard, interpolé et décalé selon la largeur réelle | Approved Document M (Royaume-Uni), table des largeurs porte/couloir |
| Virage, déambulateur | rectangle (largeur × longueur de l’aide) franchissant un angle droit | modèle géométrique |
| Demi-tour | cercle de 150 cm de diamètre pour un fauteuil ; déambulateurs : valeur indicative à remplacer par la mesure au SMR | réglementation française d’accessibilité |
| Rampe | 5 % ; toléré 8 % sur 2 m et 10 % sur 0,50 m ; palier en haut et en bas | arrêté du 20 avril 2017 (ERP neufs), règles identiques pour les logements neufs |
| Ressaut | 2 cm, ou 4 cm avec chanfrein à 33 % | idem |
| Cuvette | 45 à 50 cm | idem |

Les résultats sont une aide à la décision : ils se confirment par la mise en situation.

## Personnaliser

Dans `index.html` :
- `ERGOS` : liste des ergothérapeutes proposés.
- `AIDS` : dimensions par défaut des aides techniques (largeur, longueur, diamètre de giration, marge).
- `RD` : pièces, questions, alertes et suggestions de préconisations.
- `TECH`, `HUM`, `SUI` : listes d’aides techniques, d’aides humaines et de suites à donner.
