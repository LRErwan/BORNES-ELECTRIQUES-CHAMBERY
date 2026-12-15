# Réservation des bornes électriques - LEGENDRE Chambéry

Application web pour les places **35, 36 et 37** au sous-sol de l'agence.

## Fonctionnalités
- Vue globale des 3 places
- Planning des 5 prochains jours ouvrés, créneaux de 30 minutes entre 7h et 20h
- Réservation et annulation, libération anticipée, réservation rapide de 2h
- Design sombre aux couleurs LEGENDRE, compatible mobile

## Démarrage
Ouvrir `index.html` dans un navigateur, ou déployer comme site statique.

### Docker
```bash
docker build -t bornes-chambery .
docker run --rm -p 8080:80 bornes-chambery
```
Puis ouvrir http://localhost:8080.

## Attention : mode local uniquement
Les réservations sont conservées dans `localStorage` du navigateur. Elles **ne sont pas partagées entre les utilisateurs**. Le nom saisi n'est pas une authentification sécurisée. Ne pas utiliser pour une réservation collective réelle avant d'ajouter un backend commun et une authentification Microsoft 365.

## Logo
Le logo est chargé depuis le site web du Groupe LEGENDRE et nécessite une connexion réseau. Pour une utilisation autonome, utiliser un fichier de marque autorisé dans le dépôt et ajuster le chemin de l'image.
