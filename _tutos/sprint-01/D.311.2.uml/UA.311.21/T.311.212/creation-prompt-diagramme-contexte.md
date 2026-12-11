---
layout: tuto
title: "Modéliser le contexte et les cas d'utilisation du Blog (US-01)"
sous_titre: "Documenter le périmètre fonctionnel de consultation publique en Mermaid"
slug: "creation-prompt-diagramme-contexte"
slug_domaine: "uml"
slug_ua: "modelisation-uml-contexte-uc"
permalink: /tutos/creation-prompt-diagramme-contexte/
tuto_id: "T.311.212"
version: "normal"
ua: "UA.311.21"
maturite: "projet"
type: "tuto-tache"
etape: 1006
nav_order: 2
simplified: true
en_construction: false
branche: "sprint1"
statut_realisation: "a_realiser"
---

## 1. Prérequis
- **Base requise :** Diagramme de contexte boîte noire, acteurs primaires/secondaires et syntaxe Mermaid.
- **Prérequis de projet :** Product Backlog initial et User Story **US-01** disponibles sur la branche `sprint1`.

## 2. Travail à Faire
Modélisez le diagramme de contexte (acteurs Visiteur et Lauréat) et les cas d'utilisation de consultation publique du **Blog des Lauréats** en Mermaid dans `docs/conception/contexte-cas-utilisation.md`, avec traçabilité explicite vers **US-01**.

## 3. Étapes de Réalisation
1. **Étape 1 — Créer le fichier de conception :**
   Créez le fichier cible depuis PowerShell :

```bash
mkdir -Force docs/conception
echo "" > docs/conception/contexte-cas-utilisation.md
```

2. **Étape 2 — Écrire le diagramme de contexte boîte noire :**
   Ajoutez un bloc `flowchart LR` isolant le système *Blog des Lauréats* et ses acteurs externes (`Visiteur`, `Lauréat`).
3. **Étape 3 — Modéliser les cas d'utilisation de US-01 :**
   Décrivez en Mermaid les cas d'utilisation du Sprint 1 (*Consulter la page d'accueil*, *Lire un article publié*) et reliez-les explicitement à `US-01`.

## 4. Livrables & Critères de Validation
- **Livrables attendus :**
  - `docs/conception/contexte-cas-utilisation.md`
- **Critères de validation :**
  - [ ] Le diagramme de contexte isole clairement le système des acteurs externes.
  - [ ] Les cas d'utilisation traduisent fidèlement `US-01` (liste d'accueil et détail d'un article).
  - [ ] La syntaxe Mermaid est valide sans erreur de rendu.
