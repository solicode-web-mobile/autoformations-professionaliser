---
layout: tuto
title: "Créer le User Flow de la page d'accueil du Blog"
sous_titre: "Dessiner le parcours des lecteurs et auteurs sur la page d'accueil du Blog des Lauréats"
slug: "user-flow-page-accueil-blog"
slug_domaine: "design"
slug_ua: "UA.311.12"
permalink: /tutos/user-flow-page-accueil-blog/
tuto_id: "T.311.123"
version: "normal"
ua: "UA.311.12"
type: "tuto-tache"
etape: 62
nav_order: 3
branche: "sprint0"
livrable_sprint: "docs/conception/user-flow.md"
---

## 1. Travail à Faire
- À partir des Personas (**Youssef**, **Sara**, et un **visiteur**), dessinez le parcours utilisateur sur la page d'accueil du **Blog des Lauréats** dans `docs/conception/user-flow.md` :
  - Parcours principal : Arrivée sur l'accueil (`/`) → Lecture de la Hero Section → Filtres par catégorie ou recherche → Cartes d'articles → Modale de lecture rapide ou fiche lauréat.
  - Cas particuliers : Accès à `/login` (*Espace Lauréat*) et affichage de l'état vide quand aucun article ne correspond.

## 2. Prérequis
- **Base requise :** Avoir terminé l'atelier `T.311.121` sur Mermaid.
- **Prérequis de projet :** Le fichier `docs/analyse/personas.md` est rédigé sur la branche `sprint0`.

## 3. Étapes de Réalisation

1. **Étape 1 — Lister les acteurs et objectifs du parcours :**
   Notez les besoins de Youssef, de Sara et d'un visiteur sur la page d'accueil.
2. **Étape 2 — Écrire le diagramme Mermaid (`flowchart TD`) :**
   Dessinez le parcours complet avec les filtres, la recherche, l'état vide et le choix de lecture.
3. **Étape 3 — Décrire les étapes et les cas limites :**
   Expliquez brièvement chaque étape (Navbar, Hero, Filtres, Cartes, Pagination) et les cas particuliers (état vide, mobile, erreur).

## 4. Livrables & Critères de Validation
- **Livrable attendu :** `docs/conception/user-flow.md`
- **Résultat de référence du formateur :** [user-flow.md (solution-imitation-n3)](https://github.com/labs-web/solution-imitation-n3/blob/main/sprint-00/docs/conception/user-flow.md)
- **Critères de validation :**
  - Le diagramme Mermaid est valide et couvre le parcours complet avec l'état vide.
  - Les étapes et cas limites sont décrits clairement.
