---
layout: tuto
title: "Initialiser le dépôt Git et l'espace projet vitrine"
sous_titre: "Configurer l'espace de travail local, le suivi de version Git et la documentation vitrine du projet"
slug: "initialiser-depot-git"
slug_domaine: "realisation-projet-sprints"
slug_ua: "UA.352.11"
permalink: "/tutos/initialiser-depot-git/"
tuto_id: "T.352.111"
version: "normal"
ua: "UA.352.11"
type: "tuto-tache"
etape: 1
nav_order: 1
branche: "sprint0"
livrable_sprint: "README.md"
---

## 1. Travail à Faire
Initialisez l'espace de travail du *Blog des Lauréats* avec l'architecture de dossiers suivante :

```text
blog-laureats/
├── docs/
│   ├── cadrage/        # Présentation du projet et liste des outils
│   ├── analyse/        # Compréhension des besoins et profils utilisateurs
│   ├── produit/        # Vision produit
│   ├── conception/     # Parcours utilisateurs et maquettes d'écran
│   └── architecture/   # Décisions d'architecture logicielle
├── scrum/              # Carnet des fonctionnalités (Product Backlog)
├── sprints/            # Suivi et bilans des sessions
├── tutoriels/          # Vos travaux pratiques et ateliers
├── src/                # Code source de l'application
├── .gitignore
└── README.md
```

## 2. Prérequis
- **Base requise :** Commandes de base du terminal PowerShell, Git installé et compte GitHub actif.
- **Prérequis de projet :** Aucun (tâche de démarrage).

## Rôle de chaque dossier
- `docs/cadrage/` : contient la présentation simple du projet et la liste des outils utilisés.
- `docs/analyse/` : regroupe les fiches de compréhension des besoins des utilisateurs.
- `docs/produit/` : décrit l'objectif principal du produit.
- `docs/conception/` : contient les parcours d'écran et les maquettes HTML.
- `docs/architecture/` : garde la trace des choix d'organisation du code.
- `scrum/` et `sprints/` : servent à suivre l'avancement du projet étape par étape.
- `tutoriels/` : accueille vos exercices pratiques personnels.
- `src/` : contiendra le code de l'application Web.

## 3. Étapes de Réalisation

1. **Étape 1 — Préparer le dossier et les répertoires :** Créez le dossier racine du projet puis l'arborescence des dossiers présentée ci-dessus.
2. **Étape 2 — Initialiser Git et `.gitignore` :** Initialisez le dépôt Git local et ajoutez un fichier `.gitignore` adapté (fichiers système, dépendances `vendor/`, `node_modules/`).
3. **Étape 3 — Rédiger `README.md` :** Créez et complétez `README.md` à la racine avec :
   - Le nom du projet (*Blog des Lauréats*) et une description courte en deux phrases.
   - La liste des outils principaux (PHP, Laravel, MySQL, Tailwind CSS, Preline UI, Alpine.js, PHPUnit).
   - La mention de l'équipe : l'apprenant et le formateur (rôle *Product Owner*).
4. **Étape 4 — Publier sur GitHub et créer la branche `sprint0` :**

```bash
git init
gh repo create blog-laureats --public --source=. --remote=origin
git checkout -b sprint0
```

## 4. Livrables & Critères de Validation
- **Livrable attendu :** Dépôt Git initialisé avec l'arborescence complète et le fichier `README.md`.
- **Critères de validation :**
  - Tous les dossiers de l'architecture sont créés.
  - Le fichier `README.md` présente le projet et les outils principaux.
  - Le dépôt GitHub est accessible avec la branche `sprint0`.
