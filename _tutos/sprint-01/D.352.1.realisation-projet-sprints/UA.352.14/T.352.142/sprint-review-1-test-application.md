---
layout: tuto
title: "Animer la Sprint Review 1 : démonstration et test de l'application avec les utilisateurs"
sous_titre: "Faire tester /, /articles/{id} et 404 sur l'app S1, rédiger pv-review-1.md et acter le GO"
slug: "sprint-review-1-test-application"
slug_domaine: "realisation-projet-sprints"
slug_ua: "cloture-sprint1"
permalink: /tutos/sprint-review-1-test-application/
tuto_id: "T.352.142"
version: "normal"
ua: "UA.352.14"
type: "tuto-tache"
etape: 1141
nav_order: 2
branche: "sprint1"
livrable_sprint: "sprints/pv-review-1.md"
---

## 1. Travail à Faire
Animez la **Sprint Review 1** : démontrez l'application Laravel développée pendant le Sprint 1, faites-la tester en direct par les utilisateurs cibles (`docs/design-thinking/test-utilisateur-sprint-1.md`), puis validez l'acceptation de `US-01` et la décision **GO** dans `sprints/pv-review-1.md`.

## 2. Prérequis
- **Base requise :** Rôle de la Sprint Review Scrum (valider une application réelle déjà développée avec le Product Owner et les utilisateurs, à ne pas confondre avec le test d'une maquette HTML avant codage).
- **Fichiers de départ :** `docs/qualite/rapport-dod-sprint-1.md` et `sprints/sprint-1.md` (branche `sprint1`).

## 3. Étapes de Réalisation

1. **Étape 1 — Démontrer l'application Sprint 1 en direct :** Démarrez le serveur Laravel (`php artisan serve`) et présentez les 3 parcours réels : page d'accueil `/` (5 articles publiés, brouillon masqué), page détail `/articles/{id}` et page `404` sur un brouillon ou un ID inconnu.
2. **Étape 2 — Faire tester l'application par les utilisateurs :** Observez les utilisateurs représentatifs (*Youssef*, *Sara*, *Karim*) sur ordinateur et mobile (`375px`) sur les 3 parcours, puis notez leurs retours (`+`, `-`, `?`, `!`) dans `docs/design-thinking/test-utilisateur-sprint-1.md`.
3. **Étape 3 — Valider `US-01` et rédiger `sprints/pv-review-1.md` :** Vérifiez l'audit DoD, actez l'acceptation de `US-01` (`2` Story Points) et inscrivez la décision collégiale **GO** pour autoriser le Sprint 2.

## 4. Livrables & Critères de Validation
- **Livrables attendus :** `sprints/pv-review-1.md` et `docs/design-thinking/test-utilisateur-sprint-1.md`.
- **Critères de validation :**
  - Les utilisateurs ont testé l'application Sprint 1 réelle (`/`, `/articles/{id}`, `404`) et leurs retours sont consignés dans `docs/design-thinking/test-utilisateur-sprint-1.md`.
  - `sprints/pv-review-1.md` relie la démonstration au rapport DoD, accepte `US-01` et acte la décision **GO**.
