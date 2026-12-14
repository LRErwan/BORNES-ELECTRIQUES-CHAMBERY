# Version de production Microsoft 365 + Teams

## Architecture recommandée
- **Power Apps Canvas** : formulaire et affichage mobile des 3 places.
- **Liste SharePoint** `ReservationsBornesChambery` : colonnes `Title` (texte), `Place` (choix 35/36/37), `Debut` (date/heure), `Fin` (date/heure), `UtilisateurEmail` (texte), `UtilisateurNom` (texte), `Statut` (choix Active/Annulee).
- **Microsoft Teams** : ajouter l'application Power Apps en onglet dans l'équipe de l'agence.
- **Power Automate ou service transactionnel** : contrôle serveur anti-chevauchement. Une simple formule Power Apps `LookUp` avant `Patch` n'est pas atomique et n'empêche pas deux réservations simultanées.

## Parcours utilisateur
1. Identification via compte Microsoft 365 de l'agence.
2. Choix de la place 35, 36 ou 37 et des horaires.
3. Contrôle de disponibilité côté serveur et enregistrement.
4. Affichage des réservations partagées ; `Refresh` périodique via Timer Power Apps (par exemple toutes les 15 à 30 secondes), et à chaque action. **Ce n'est pas du push instantané natif**.
5. Annulation autorisée au propriétaire, avec règles de droits SharePoint adaptées.

## Points à valider avant mise en production
- Site SharePoint et équipe Teams cibles, permissions et licences Power Apps/Power Automate.
- Gestion des collisions concurrentes via mécanisme de verrouillage/stockage atomique, idéalement une API/Dataverse avec contrainte unique par tranche horaire.
- Fuseau Europe/Paris, durée minimale et maximale, créneaux de 30 minutes, maintenance, conservation des données.
- Protection des données personnelles : afficher seulement les informations nécessaires et appliquer les politiques internes.

## Important
Ce dépôt est une **maquette GitHub + cahier de mise en œuvre**. Il n'installe pas automatiquement une application dans le tenant Legendre et n'est pas une solution multi-utilisateur de production.
