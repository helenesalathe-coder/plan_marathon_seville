# Plan Séville 2027 — app web installable

Ce dossier contient une PWA statique autonome, préparée à partir du plan Excel. Elle conserve les séances cochées dans le navigateur et met les fichiers en cache pour un usage hors connexion après le premier chargement.

## Installation sur iPhone

1. Héberger tous les fichiers de ce dossier sur un site HTTPS. Le site doit être servi depuis le même dossier que `index.html`.
2. Ouvrir l’URL dans Safari sur l’iPhone.
3. Toucher Partager → Sur l’écran d’accueil, activer « Ouvrir comme app web » si l’option apparaît, puis Ajouter.

## Confidentialité

Il n’y a aucun compte, serveur de données ni synchronisation. Les coches sont stockées sur l’appareil. Les séances sont intégrées dans le fichier HTML : choisir un hébergement privé si le plan ne doit pas être accessible à toute personne disposant de l’adresse.
