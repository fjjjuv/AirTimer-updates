# AirTimer — Mises à jour

Canal officiel des mises à jour de l'app **AirTimer**
(chronos/minuteurs multi-timers + bulles flottantes, par fjjjuv).

## Comment ça marche

- Chaque version = une **release GitHub taggée** (`v2`, `v3`…) avec
  l'APK en asset.
- `version.json` pointe vers la dernière version.
- L'app vérifie automatiquement **toutes les 24 h** si une release plus
  récente existe (comparaison du `versionCode` = numéro du tag).
- Bouton **"Vérifier maintenant"** dans Paramètres → Mise à jour.
- Si une version plus récente existe : l'app le signale, un tap sur
  **"⬆ Installer"** télécharge l'APK et lance l'installateur Android.

## Releases

La dernière version est toujours sur
[github.com/fjjjuv/AirTimer-updates/releases/latest](https://github.com/fjjjuv/AirTimer-updates/releases/latest).

## Code source

Le code source complet vit sur le repo privé `fjjjuv/AirTimer` —
ce dépôt-ci ne sert qu'à distribuer les APK signés.
