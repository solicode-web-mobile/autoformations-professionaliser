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
type: "tuto-atelier"
etape: 1100
nav_order: 1
branche: "sprint1"
---

## 1. Contexte & Enjeux
Lorsque vos tests créent et lisent des articles en base MySQL, chaque test doit partir d'une base propre pour ne pas influencer les suivants. Le trait `RefreshDatabase` de Laravel remet à zéro les tables sur la base de test (`.env.testing`) entre chaque test.

Cet atelier vous apprend à tester un **Service métier** (test unitaire) et des **routes HTTP 200/404** (test Feature) avec des **Factories**.

## 2. Ce que vous devez apprendre
- Utiliser le trait `RefreshDatabase` pour isoler chaque cas de test sous MySQL.
- Créer des états distincts en base avec les **Factories** (ex : publié vs brouillon).
- Tester les méthodes d'une classe Service isolée.
- Vérifier les codes HTTP (`assertOk()`, `assertNotFound()`) et le contenu HTML (`assertSee()`, `assertDontSee()`).

## 3. Travail à faire
Ancrez vos exemples sur votre **Projet Technique individuel** (la solution de référence du formateur dans `solution-ua-lab/` illustre le cas modèle **TodoList**, sans format Slide).

1. **Étape 1 — Comprendre `RefreshDatabase` :** Expliquez le rôle du trait sur la base de test `.env.testing`.
2. **Étape 2 — Créer des données avec les Factories :** Illustrez la création d'enregistrements publiés et non publiés dans un test.
3. **Étape 3 — Tester le Service et les routes :** Rédigez un exemple d'assertions HTTP 200 et 404 dans votre fiche de synthèse.

## 4. Pistes de recherche active
- Que fait exactement le trait `use RefreshDatabase;` au début et à la fin d'un test Laravel ?
- Comment créer 3 enregistrements publiés et 2 brouillons dans un test grâce à une Factory ?
- Quelle est la différence entre `assertStatus(404)` et `assertNotFound()` ?
- Pourquoi faut-il tester à la fois le Service (`tests/Unit/`) et les routes (`tests/Feature/`) ?

## 5. Livrables attendus & Critères de validation
- **Livrable apprenant :** `tutoriels/tdd/tests-unitaires-feature-couches/refresh-database-tests-unit-feature/decouvrir-refresh-database-tests-unit-feature.md`
- **Critères de validation :**
  - L'isolation par `RefreshDatabase` et l'usage des Factories sont expliqués.
  - Les assertions HTTP 200 et 404 sont illustrées.
  - Les exemples sont ancrés sur votre Projet Technique individuel.

## 6. Glossaire
- **RefreshDatabase :** Trait PHPUnit de Laravel qui réinitialise la base de test à chaque test.
- **Test Feature :** Test qui simule une vraie requête HTTP vers une route et vérifie la réponse.
