# Humeur — PWA

Application de suivi d'humeur en français, conçue pour fonctionner hors ligne.

## Démarrage
Une PWA doit être servie depuis une origine sécurisée (HTTPS), ou depuis `localhost`.
Pour tester sur un ordinateur avec Python : `python -m http.server 8000`, puis ouvrir `http://localhost:8000`.

Pour l'installer sur Android :
1. Héberger le dossier sur un site HTTPS (par exemple GitHub Pages ou un hébergement personnel).
2. Ouvrir l'adresse dans Chrome sur le téléphone.
3. Menu ⋮ → « Installer l'application » ou « Ajouter à l'écran d'accueil ».

## Données et confidentialité
- Les mesures sont conservées dans IndexedDB sur l'appareil.
- Aucun compte, serveur, publicité ou transmission de données.
- Les données du navigateur peuvent être perdues si les données du site sont effacées ou si l'application est désinstallée.
- Export CSV disponible depuis l'onglet Historique. Conserver régulièrement une copie de ce fichier.

## Fonctionnalités
- Échelle d'humeur de 1 à 7.
- Saisie matin / midi / soir / autre, heure modifiable, note facultative.
- Plusieurs mesures par jour possibles.
- Historique avec modification et suppression.
- Statistiques sur 7, 30, 90 jours ou 12 mois, calendrier mensuel.
