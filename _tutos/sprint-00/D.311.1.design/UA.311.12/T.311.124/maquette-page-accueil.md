---
layout: tuto
title: "Créer l'UI Kit et la maquette de la page d'accueil"
sous_titre: "Définir l'UI Kit et assembler la maquette HTML responsive du Blog des Lauréats"
slug: "maquette-page-accueil"
slug_domaine: "design"
slug_ua: "UA.311.12"
permalink: "/tutos/maquette-page-accueil/"
tuto_id: "T.311.124"
version: "normal"
ua: "UA.311.12"
type: "tuto-tache"
etape: 13
nav_order: 4
branche: "sprint0"
livrable_sprint: "docs/conception/maquettes/index.html"
---

## 1. Travail à Faire
- Documentez l'UI Kit du **Blog des Lauréats** dans `docs/conception/ui-kit.md` (couleurs, tailles de texte, boutons, badges, champ de recherche, cartes d'articles, navigation et pied de page).
- Créez la maquette HTML interactive de la page d'accueil dans `docs/conception/maquettes/index.html` avec **Tailwind CSS** et **Alpine.js** :
  - **Header / Navbar :** Logo, recherche, liens de navigation et bouton *Espace Lauréat*.
  - **Hero Section :** Titre d'accroche, chiffres clés et bouton *Explorer les articles*.
  - **Barre de filtres :** *Tous*, *Conseils Carrière*, *Tutoriels Laravel*, *Insertion Professionnelle*, *Architecture & Bonnes Pratiques*.
  - **Grille de cartes d'articles :** Cartes cliquables ouvrant une modale de lecture rapide, plus un état vide si aucun résultat.
  - **Footer :** Liens utiles et informations du projet.

## 2. Prérequis
- **Base requise :** Avoir terminé l'atelier `T.311.122` sur l'UI Kit et Tailwind CSS.
- **Prérequis de projet :** Le fichier `docs/conception/user-flow.md` est rédigé sur la branche `sprint0`.

## 3. Étapes de Réalisation

1. **Étape 1 — Rédiger l'UI Kit (`docs/conception/ui-kit.md`) :**
   Définissez la palette de couleurs (`indigo-600`, couleurs par catégorie, neutres `slate`), les tailles de texte et les classes Tailwind des composants.
2. **Étape 2 — Assembler la maquette (`docs/conception/maquettes/index.html`) :**
   Créez la page HTML responsive avec Tailwind CSS et Alpine.js pour filtrer les articles par catégorie ou par recherche, et ouvrir un article en modale.
3. **Étape 3 — Vérifier l'affichage responsive :**
   Testez la page dans le navigateur sur écran ordinateur et sur mobile (menu tiroir et grille à 1 colonne).

## 4. Livrables & Critères de Validation
- **Livrables attendus :** `docs/conception/ui-kit.md` et `docs/conception/maquettes/index.html`
- **Résultats de référence du formateur :**
  - [ui-kit.md (solution-imitation-n3)](https://github.com/labs-web/solution-imitation-n3/blob/main/sprint-00/docs/conception/ui-kit.md)
  - [maquettes/index.html (solution-imitation-n3)](https://github.com/labs-web/solution-imitation-n3/blob/main/sprint-00/docs/conception/maquettes/index.html)
- **Critères de validation :**
  - L'UI Kit liste les couleurs, textes et composants avec leurs classes Tailwind CSS.
  - La maquette HTML fonctionne sans débordement sur mobile et grand écran avec filtres actifs.
