# Yelley Immobilier

Application web de gestion locative et de suivi de construction, en une seule page autonome (`index.html`).
Les données restent dans le navigateur de l'utilisateur, chiffrées avec les mots de passe des comptes. Aucun serveur n'est nécessaire.

## Modules

- **Propriétaires, cours et maisons** : registre, locataires, loyers, modalité de paiement (d'avance ou à terme échu) et jour d'échéance.
- **Quittances** individuelles ou groupées, avec les dépenses liées.
- **Relances, avis d'échéance et mises en demeure** (PDF ou WhatsApp).
- **Contrats de bail et états des lieux** (loi n° 2019-576), par maison ou par cour, avec duplication des lignes et gestion des fins de contrat.
- **Chantiers de construction** : budget par étape, rubriques et sous-rubriques de dépenses créées par l'utilisateur, suivi des travaux (tâches, avancement, planning), dépenses, journal de chantier, tableau de bord, exports PDF et Excel.
- **États périodiques** par propriétaire, **sauvegarde chiffrée**, **organisations** multiples, **accès** par rôles (administrateur, gestionnaire, lecteur), **guide** et **aide**.
- **Démonstration** : l'organisation de démonstration (identifiant `demo`, mot de passe `Demo2026!`) contient 3 ans de données fictives et un chantier fictif.

## Déploiement sur GitHub Pages

Le dépôt contient tout ce qu'il faut à la racine :

| Fichier | Rôle |
| --- | --- |
| `index.html` | l'application |
| `manifest.webmanifest` | déclaration de l'application installable (nom, couleurs, icônes, raccourcis) |
| `sw.js` | service worker : fonctionnement hors connexion et installation |
| `icons/` | icônes 192 et 512 px, icône « maskable », icône iPhone, favicon |

1. Placez ces fichiers à la racine de la branche `main`.
2. Dans le dépôt : **Settings → Pages → Build and deployment → Deploy from a branch**, branche `main`, dossier `/ (root)`.
3. L'adresse est de la forme `https://<compte>.github.io/<dépôt>/`.

Tous les chemins sont relatifs : l'application fonctionne dans un sous-dossier de GitHub Pages.

## Installation sur téléphone et ordinateur

L'installation exige une adresse en **https** (GitHub Pages convient). Le bouton **Installer** apparaît en haut de l'écran.

- **Android (Chrome)** : menu ⋮, puis « Installer l'application ».
- **iPhone et iPad (Safari)** : bouton Partager, puis « Sur l'écran d'accueil ».
- **Windows, Linux, ChromeOS (Chrome ou Edge)** : icône d'installation dans la barre d'adresse.
- **Mac (Safari 17 ou plus récent)** : Fichier, puis « Ajouter au Dock ».

Une fois installée, l'application s'ouvre en plein écran et fonctionne sans connexion. Les bibliothèques PDF et Excel et les polices sont mises en cache après la première ouverture en ligne.
**Mise à jour et icône.** Quand vous remplacez les fichiers du dépôt, l'application installée récupère la nouvelle version à l'ouverture suivante avec connexion (un bandeau propose de recharger). Les icônes sont versionnées (`icons/*-v2.png`) et le manifeste porte un identifiant stable : sur Android et ordinateur, le nom et l'icône de l'application déjà installée (y compris l'ancienne « Registre Immobilier ») se mettent à jour d'eux-mêmes, généralement sous 24 heures. Le lien « Rechercher une mise à jour » en bas de l'écran force la vérification. Sur iPhone et iPad, iOS ne change jamais l'icône : supprimez-la et ajoutez de nouveau l'application (après avoir exporté une sauvegarde). Pour la prochaine version d'icône, renommez les fichiers (`-v3`) et incrémentez `VERSION` dans `sw.js`.

**Attention aux données.** Elles sont stockées sur l'appareil. Sur iPhone et iPad, l'application installée a un stockage distinct de Safari : exportez une sauvegarde depuis Safari puis importez-la dans l'application installée. Faites une sauvegarde régulière (menu Sauvegarde).

## Auteur

Application développée par Mamadou Sissao, consultant : msissao.consulting@gmail.com.

## Avertissements

- Les modèles de contrat de bail et d'état des lieux doivent être validés par un juriste ou un notaire avant usage.
- Les montants, plannings et estimations du module Chantiers sont des aides à la décision.
