# ⚡ Réservation de bornes électriques — Agence de Chambéry

Application web légère, autonome et mobile-first permettant aux collaborateurs de l'**Agence de Chambéry** de réserver et suivre en temps réel l'occupation des **3 bornes de recharge** situées au sous-sol (**Place 35**, **Place 36** et **Place 37**).

---

## ✨ Fonctionnalités principales

- **Vue Planning par défaut :** Grille horaire interactive de `07h00` à `20h00` découpée par tranches de **30 minutes** pour les **Places 35, 36 et 37**.
- **Navigation sur les 5 prochains jours ouvrés :** Barre d'accès rapide au-dessus du planning affichant uniquement les jours ouvrés (**Lundi à Vendredi**, week-ends exclus).
- **Réservation flexible :** Choix libre de l'heure de début et de la durée par tranches de 30 minutes (`0h30` à `8h00`) avec détection automatique des conflits horaires.
- **Actions rapides (type PayByPhone / EasyPark) :**
  - **« Réserver 2h dès que possible » :** Attribue automatiquement le premier créneau libre de 2h sur l'une des 3 bornes.
  - **« Libérer ma place maintenant » :** Clôture immédiatement une session en cours pour rendre la borne disponible aux collègues.
- **Vue « État en direct » :** Aperçu instantané de la disponibilité des 3 bornes au sous-sol.
- **Identification simple :** Fenêtre d'accueil demandant le prénom et le nom au premier accès avec mémorisation automatique dans le navigateur (`localStorage`).

---

## 📁 Structure du dépôt

```text
.
├── index.html   # Application web complète (HTML, Tailwind CSS, JavaScript)
└── README.md    # Documentation et guide de déploiement
```

---

## 🚀 Mettre le site en ligne gratuitement avec GitHub Pages

Cette application ne nécessite aucun serveur ni compilation : un simple hébergement statique via **GitHub Pages** suffit pour la rendre accessible depuis un ordinateur ou un smartphone (et générer un QR Code à coller devant les bornes au sous-sol).

### Étape 1 : Créer le dépôt GitHub
1. Connectez-vous sur [GitHub](https://github.com) et cliquez sur **New repository** (`+` en haut à droite).
2. Nommez le dépôt (exemple : `bornes-electriques-chambery`).
3. Choisissez la visibilité (**Public** pour utiliser GitHub Pages gratuitement avec un compte standard, ou **Private** avec un compte GitHub Pro/Enterprise).
4. Cliquez sur **Create repository**.

### Étape 2 : Ajouter les fichiers
1. Dans votre nouveau dépôt, cliquez sur **uploading an existing file** (ou **Add file > Upload files**).
2. Glissez-déposez le fichier **`index.html`** (renommez votre fichier HTML en `index.html` s'il porte un autre nom) ainsi que ce fichier **`README.md`**.
3. Cliquez sur **Commit changes**.

### Étape 3 : Activer GitHub Pages
1. Allez dans l'onglet **Settings** (Paramètres) du dépôt.
2. Dans le menu latéral gauche, cliquez sur **Pages**.
3. Sous la section **Build and deployment > Source**, sélectionnez **Deploy from a branch**.
4. Sous **Branch**, sélectionnez **`main`** (ou `master`), laissez le dossier sur **`/ (root)`**, puis cliquez sur **Save**.
5. Patientez 1 à 2 minutes et actualisez la page : l'adresse publique de votre application apparaît en haut sous la forme :
   `https://<votre-identifiant>.github.io/bornes-electriques-chambery/`

---

## ℹ️ Notes techniques

- **Stockage des données :** Par défaut, l'application autonome (`index.html`) sauvegarde les réservations et le nom de l'utilisateur dans le stockage local du navigateur (`localStorage`).
- **Partage multi-utilisateurs temps réel :** Pour synchroniser les réservations entre tous les téléphones et PC de l'agence, connectez l'application à une base de données partagée (liste **Microsoft SharePoint**, **Firebase**, ou **Supabase**).
