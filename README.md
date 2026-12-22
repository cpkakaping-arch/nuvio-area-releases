# Nuvio Area Streaming — mises à jour

Ce dépôt public contient les APK de mise à jour de l'application Android **Nuvio Area Streaming** (`com.nuvio.area.app`).

> Le dépôt doit rester **public** : l'application interroge l'API GitHub sans jeton de connexion.

## Fonctionnement

- L'application vérifie les nouvelles versions via l'API GitHub de ce dépôt (canal Stable ou Beta dans Réglages → À propos).
- Chaque **release** contient l'APK `androidApp-full-arm64-v8a-release.apk`.
- Le **tag** de la release est le numéro de version (par exemple `1.1.0-beta.10`).
- Le texte de la release sert de notes de version dans l'application.
- Pour une version bêta, cocher « prerelease » : elle n'est proposée qu'aux utilisateurs du canal Beta.

## Publier une nouvelle version

1. Augmenter `MARKETING_VERSION` et `CURRENT_PROJECT_VERSION` dans `iosApp/Configuration/Version.xcconfig`.
2. Compiler `:androidApp:assembleFullRelease` avec la même clé de signature que l'application installée.
3. Créer une release avec ce numéro comme tag et y joindre l'APK.
4. Sur le téléphone, l'application détecte la release au démarrage ou via « Rechercher des mises à jour », puis la télécharge et l'installe.

## Première installation

L'application déjà installée pointe encore vers l'ancien dépôt. Installer une fois manuellement l'APK qui contient cette nouvelle adresse (par exemple avec `adb install -r`). Les mises à jour suivantes passent ensuite par l'application.
