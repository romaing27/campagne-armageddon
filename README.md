# Campagne Armageddon

Suivi de la campagne narrative Warhammer 40 000 du groupe : batailles, scores en direct, phases et alliances.
Application web installable (PWA), hébergée par GitHub Pages, données partagées dans Firebase Firestore.

## Fichiers
- `index.html` : l'application
- `config.js` : configuration Firebase du projet (valeurs publiques)
- `sw.js`, `manifest.webmanifest`, icônes : installation sur téléphone et fonctionnement hors ligne
- `firestore.rules` : règles de sécurité à coller dans la console Firebase (Firestore > Règles)

## Accès
Le lien partagé au groupe contient le code de la campagne (`?c=...`). Ce code n'est jamais écrit dans ce dépôt :
sans lui, personne ne peut lire ni modifier les données.
