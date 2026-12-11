---
layout: tuto
title: "Discovery S2, Sprint Review 1 et Rétrospective 1"
sous_titre: "Préparer le raffinement du Sprint 2 et clôturer officiellement le Sprint 1"
slug: "discovery-s2-review-retrospective-s1"
slug_domaine: "realisation-projet"
slug_ua: "cadrage-execution-sprint1"
permalink: /tutos/discovery-s2-review-retrospective-s1/
tuto_id: "T.351.236"
version: "normal"
ua: "UA.351.23"
maturite: "projet"
type: "tuto-tache"
etape: 1028
nav_order: 6
simplified: true
en_construction: false
branche: "sprint1"
statut_realisation: "a_realiser"
---

## 1. Prérequis
- **Base requise :** Backlog Refinement (Discovery) et animation de Sprint Review / Rétrospective.
- **Prérequis de projet :** Rapport DoD (`docs/qualite/rapport-dod-sprint-1.md`) et résultats des tests d'utilisabilité (`docs/recette/tests-utilisabilite.md`) validés sur la branche `sprint1`.

## 2. Travail à Faire
Préparez le raffinement du Sprint 2 dans `scrum/backlog-refinement-s2.md`, puis animez la **Sprint Review 1** et la **Sprint Retrospective 1** pour clôturer le Sprint 1.

## 3. Étapes de Réalisation
1. **Étape 1 — Rédiger `scrum/backlog-refinement-s2.md` :**
   Créez le fichier depuis PowerShell et intégrez les retours ergonomiques issus des tests d'utilisabilité pour affiner les prochaines User Stories du Sprint 2 :

```bash
mkdir -Force scrum
echo "" > scrum/backlog-refinement-s2.md
```

2. **Étape 2 — Animer la Sprint Review 1 :**
   Présentez en direct la page d'accueil dynamique, la consultation d'un article publié, la page 404 personnalisée et les résultats PHPUnit devant les parties prenantes.
3. **Étape 3 — Animer la Sprint Retrospective 1 :**
   Identifiez les points forts, les blocages rencontrés durant le Sprint 1 et formalisez au moins 2 actions concrètes d'amélioration pour le Sprint 2.

## 4. Livrables & Critères de Validation
- **Livrables attendus :**
  - `scrum/backlog-refinement-s2.md`
- **Critères de validation :**
  - [ ] `scrum/backlog-refinement-s2.md` prépare les prochaines User Stories et maquettes sans blocage.
  - [ ] La Sprint Review 1 valide l'incrément du Sprint 1 et la Rétrospective 1 définit des actions d'amélioration.
