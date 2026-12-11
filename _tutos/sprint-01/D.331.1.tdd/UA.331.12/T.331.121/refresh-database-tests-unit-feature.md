---
layout: tuto
title: "Tests Unit (Service) et Feature (HTTP) avec RefreshDatabase"
sous_titre: "Isoler la base de test MySQL avec RefreshDatabase et utiliser les Factories dans PHPUnit"
slug: "refresh-database-tests-unit-feature"
slug_domaine: "tdd"
slug_ua: "tests-unitaires-feature-couches"
permalink: /tutos/refresh-database-tests-unit-feature/
tuto_id: "T.331.121"
version: "normal"
ua: "UA.331.12"
maturite: "lab"
type: "tuto-atelier"
etape: 1011
nav_order: 1
simplified: true
en_construction: false
branche: "sprint1"
statut_realisation: "a_realiser"
---

## 1. Contexte & Enjeux
Lorsque vos tests créent et lisent des articles en base MySQL, chaque test doit partir d'une base propre pour ne pas influencer les suivants. Le trait `RefreshDatabase` de Laravel réinitialise automatiquement les tables sur la base de test (`.env.testing`) entre chaque test.

Cet atelier vous apprend à tester un **Service métier** (test unitaire/service) et des **routes HTTP 200/404** (test Feature) à l'aide des **Factories**.

## 2. Ce que vous devez apprendre
- Utiliser le trait `RefreshDatabase` pour isoler chaque cas de test sous MySQL.
- Créer des états distincts en base avec les **Factories** (ex : article publié vs brouillon).
- Tester les méthodes d'une classe Service isolée (`ArticleService`).
- Vérifier les codes HTTP (`assertOk()`, `assertNotFound()`) et le contenu HTML (`assertSee()`, `assertDontSee()`).

## 3. Travail à faire
Effectuez les recherches nécessaires et produisez une fiche de synthèse ainsi qu'un diaporama **Marp** expliquant le fonctionnement de `RefreshDatabase`, l'usage des Factories dans les tests et les assertions HTTP 200 / 404.

Ancrez vos exemples sur le sujet de votre **Projet Technique individuel**.

## 4. Pistes de recherche active
- Que fait exactement le trait `use RefreshDatabase;` au début et à la fin d'un test Laravel ?
- Comment créer 3 enregistrements publiés et 2 brouillons dans un test grâce à une Factory ?
- Quelle est la différence entre `assertStatus(404)` et `assertNotFound()` ?
- Pourquoi faut-il tester à la fois le Service (`tests/Unit/`) et les routes (`tests/Feature/`) ?

## 5. Livrables attendus & Critères de validation
- **Livrables attendus (sur votre dépôt, sous `tutoriels/tdd/tests-unitaires-feature-couches/refresh-database-tests-unit-feature/`) :**
  - Fiche de synthèse Markdown (`refresh-database-tests-unit-feature.md`).
  - Diaporama Marp (`presentation-refresh-database-tests-unit-feature.md`).
- **Critères de validation :**
  - [ ] L'isolation par `RefreshDatabase` et l'usage des Factories sont expliqués.
  - [ ] Les assertions HTTP 200 et 404 sont illustrées.
  - [ ] Les exemples sont ancrés sur votre Projet Technique individuel.
