# Bornes électriques - Agence LEGENDRE Chambéry

Application de réservation des places 35, 36 et 37.

## Déploiement
Le fichier `index.html` contient l'interface, les styles, les scripts et le logo LEGENDRE intégré.

Pour un hébergement statique, publier `index.html` à la racine du site.

Pour Docker :

```bash
docker build -t bornes-chambery .
docker run -p 8080:80 bornes-chambery
```

## Limite actuelle
Les réservations utilisent le stockage local du navigateur. Elles ne sont pas synchronisées entre collaborateurs. L'intégration Microsoft 365 / SharePoint reste à développer avant une utilisation collective.
