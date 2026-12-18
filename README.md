# InVentory Suite & BarCode Studio

Suite web et mobile dédiée à l'inventaire hors-ligne et à la génération de codes-barres :
- **Vitrine web (`index.html`)** : présentation produit, aperçu interactif d'inventaire et formulaire de demande de licence.
- **BarCode Studio (`barcode.html` / `barcode-v2.html` / `barcode-v3.html`)** : outils web côté client pour la génération de codes-barres par lot[cite: 6, 12].
- **Application Android InVentory (v1.2)** : comptage multi-terminaux sur SQLite, flux CSV et génération de codes-barres PNG à la volée[cite: 10, 11, 12].

## Nouveautés v1.2 (Android & Vitrine)
- Génération instantanée d'un code-barres à partir du code article (ex. `BOVCL1586`) avec aperçu et **export PNG** prêt à imprimer[cite: 11, 12].
- Enregistrement automatique du code généré dans `Cd barre` lors de la validation de la quantité[cite: 11, 12].
- Synchronisation de la vitrine (`Version 1.2`, compteur d'articles de référence à `10 962` et cartes fonctionnelles)[cite: 10, 12].

## Structure du dépôt
- `index.html` — Page vitrine (balises `canonical`, `description`, `robots` et Open Graph intégrées)[cite: 12].
- `barcode.html` — Point d'entrée principal de BarCode Studio référencé par la vitrine[cite: 12].
- `barcode-v2.html` / `barcode-v3.html` — Versions itératives de l'outil codes-barres.

## Publication & Référencement (GitHub Pages)
1. Placer `index.html` (et `barcode.html`) à la racine de la branche `main`.
2. Dans **Settings > Pages**, sélectionner **Deploy from a branch** (`main` / `/ (root)`).
3. Vérifier l'onglet **Actions** jusqu'à la fin du déploiement, puis contrôler l'URL canonique (`https://inventory-suite.github.io/`) et les métadonnées sociales (`og:*`)[cite: 12].

## Contact & Licence
- **Responsable :** KHALSI - Chokri[cite: 12]
- **Téléphone :** +216 58 73 76 17[cite: 12]
- **E-mail :** chokri.khalsi@gmail.com[cite: 12]
