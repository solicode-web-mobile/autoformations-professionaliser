---
layout: tuto
title: "Découverte des tests automatisés PHPUnit sous Laravel"
sous_titre: "Comprendre les tests Unit vs Feature, le motif Arrange-Act-Assert et php artisan test"
slug: "decouverte-phpunit-assertions"
slug_domaine: "tdd"
slug_ua: "premiers-tests-phpunit"
permalink: /tutos/decouverte-phpunit-assertions/
tuto_id: "T.331.111"
version: "normal"
ua: "UA.331.11"
maturite: "lab"
type: "tuto-atelier"
etape: 18
nav_order: 1
simplified: true
en_construction: false
branche: "sprint0"
statut_realisation: "a_realiser"
---

## 1. Contexte & Enjeux
Vérifier une page à la main dans le navigateur prend du temps et ne protège pas contre les régressions. **PHPUnit**, intégré nativement dans Laravel, permet d'automatiser la vérification des routes, des statuts HTTP et du contenu affiché.

Cet atelier vous fait découvrir l'anatomie d'un test PHPUnit et la différence entre un test unitaire (`Unit`) et un test de fonctionnalité HTTP (`Feature`).

## 2. Ce que vous devez apprendre
- Distinguer un test **Unit** (classe isolée) d'un test **Feature** (requête HTTP complète).
- Structurer un test selon le motif **Arrange - Act - Assert**.
- Utiliser les assertions HTTP de base (`assertStatus(200)`, `assertOk()`, `assertSee()`).
- Exécuter la suite de tests avec `php artisan test` sur une base dédiée (`.env.testing`).

## 3. Travail à faire
Effectuez les recherches nécessaires et produisez une fiche de synthèse ainsi qu'un diaporama **Marp** expliquant le rôle de PHPUnit, le motif Arrange-Act-Assert et les principales assertions HTTP.

Ancrez vos exemples sur le sujet de votre **Projet Technique individuel**.

## 4. Pistes de recherche active
- Quelle est la différence entre `tests/Unit/` et `tests/Feature/` dans Laravel ?
- Comment Laravel sait-il qu'il doit utiliser `.env.testing` pendant `php artisan test` ?
- Que fait l'instruction `$response = $this->get('/hello');` ?
- Comment vérifier qu'un texte précis apparaît bien dans la réponse HTML ?

## 5. Livrables attendus & Critères de validation
- **Livrables attendus (sur votre dépôt, sous `tutoriels/tdd/premiers-tests-phpunit/decouverte-phpunit-assertions/`) :**
  - Fiche de synthèse Markdown (`decouverte-phpunit-assertions.md`).
  - Diaporama Marp (`presentation-decouverte-phpunit-assertions.md`).
  - Journal des commandes CLI (`decouverte-phpunit-assertions.command.md`) sans commandes Git.
- **Critères de validation :**
  - [ ] La distinction Unit vs Feature est claire.
  - [ ] Le motif Arrange-Act-Assert et les assertions `assertStatus` / `assertSee` sont illustrés.
  - [ ] Les exemples sont ancrés sur votre Projet Technique individuel.
