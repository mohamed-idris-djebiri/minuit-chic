# Minuit Chic

Site d'une boutique de mode en ligne en Algérie : vitrine des articles, commande par WhatsApp et espace administrateur pour publier les articles en temps réel.

**Site en ligne** : https://mohamed-idris-djebiri.github.io/minuit-chic/

## Contexte

La boutique vend ses articles sur Instagram et prend les commandes sur WhatsApp. Il lui fallait une vitrine simple, rapide sur téléphone, que la gérante puisse mettre à jour seule, sans connaissances techniques et sans payer d'hébergement.

## Fonctionnalités

**Côté client**
- Vitrine des articles : photo, catégorie, prix en dinars et badge (Nouveau, Exclusif, Promo…).
- Fiche détaillée de chaque article.
- Bouton « Commander sur WhatsApp » qui ouvre la conversation avec un message prérempli.
- Conception mobile d'abord : menu adapté, fenêtres en bas d'écran sur téléphone.

**Côté administrateur**
- Connexion sécurisée par email et mot de passe, réinitialisation par email.
- Ajout, modification et suppression d'articles, visibles instantanément par tous les visiteurs.
- Photos redimensionnées et compressées dans le navigateur avant l'envoi.
- Changement de mot de passe depuis l'espace administrateur.

## Sécurité

- **Firebase Authentication** : aucun mot de passe n'est stocké dans la base de données.
- **Règles Firestore** (fichier `firestore.rules`) : tout le monde peut lire les articles, seul le compte administrateur peut les créer, les modifier ou les supprimer. Le reste de la base est fermé.
- Les textes venant de la base sont échappés avant affichage, pour empêcher l'injection de code dans la page.

La configuration Firebase visible dans `index.html` est publique par nature : la protection repose sur l'authentification et sur les règles Firestore.

## Architecture

| Élément | Rôle |
|---|---|
| `index.html` | Site complet : interface, styles et logique (JavaScript en modules) |
| Cloud Firestore | Base de données des articles, mise à jour en temps réel |
| Firebase Authentication | Connexion de l'administrateur |
| `firestore.rules` | Règles d'accès à la base |
| GitHub Pages | Hébergement gratuit du site |

## Technologies

HTML, CSS, JavaScript, Firebase Authentication, Cloud Firestore, GitHub Pages.

## Captures d'écran

**Accueil**

![Accueil](captures/accueil.png)

**Collection**

![Collection](captures/collection.png)

**Connexion administrateur**

![Connexion administrateur](captures/connexion-admin.png)
