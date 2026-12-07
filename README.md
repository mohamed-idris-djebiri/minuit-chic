# Minuit Chic

Site vitrine d'une boutique de mode en ligne, avec un espace administrateur pour publier les articles en temps réel. Les commandes passent par WhatsApp.

**Site en ligne** : https://mohamed-idris-djebiri.github.io/minuit-chic/

## Fonctionnalités

- Vitrine des articles : photo, catégorie, prix en dinars, badge (Nouveau, Exclusif, Promo…).
- Fiche détaillée de chaque article et bouton « Commander sur WhatsApp » avec un message prérempli.
- Espace administrateur : ajout, modification et suppression d'articles, mis à jour instantanément pour tous les visiteurs.
- Photos redimensionnées et compressées dans le navigateur avant l'envoi.
- Conception mobile d'abord : menu adapté, fenêtres en bas d'écran sur téléphone.

## Sécurité

- Connexion administrateur avec **Firebase Authentication** (email et mot de passe), réinitialisation par email.
- **Règles Firestore** (fichier `firestore.rules`) : tout le monde peut lire les articles, seul le compte administrateur peut les modifier. Aucune autre donnée n'est accessible.
- Les textes venant de la base sont échappés avant affichage, pour éviter l'injection de code.

La configuration Firebase présente dans `index.html` est publique par nature : la protection repose sur l'authentification et les règles Firestore.

## Technologies

HTML, CSS, JavaScript (modules), Firebase Authentication, Cloud Firestore, GitHub Pages.

## Captures d'écran

![Accueil](captures/accueil.png)
![Collection](captures/collection.png)
