# Réservation des bornes électriques - Chambéry

## Contenu
- `index.html` : prototype interactif compatible GitHub Pages, pour les **places 35, 36 et 37**.
- `ARCHITECTURE-M365.md` : mise en œuvre de la version professionnelle Microsoft 365 / Teams.

## Déployer le prototype sur GitHub
1. Créer un dépôt GitHub.
2. Décompresser le ZIP et envoyer les fichiers à la racine du dépôt (`Add file > Upload files`).
3. `Commit changes`.
4. `Settings > Pages > Deploy from a branch > main > / (root) > Save`.

**Attention :** le prototype utilise `localStorage`. Les réservations ne sont pas partagées, l'identité est saisie librement et les annulations ne sont pas protégées. Ne pas utiliser pour des réservations réelles. GitHub Pages ne fournit ni authentification Microsoft 365 ni base de données.

Pour une version Teams réellement partagée, suivre `ARCHITECTURE-M365.md`. Le code HTML ne peut pas être directement importé comme application Power Apps : il faut construire l'application Power Apps séparément.
