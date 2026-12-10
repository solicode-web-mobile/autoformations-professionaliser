---
title: "Tests Unitaires (Service) et Tests Feature (Consultation) PHPUnit"
layout: ua
code: "UA.331.12"
slug: "tests-unitaires-feature-couches"
maturite: "ua-lab-non_guidee"
ordre: 5
competence: "C.331"
domaine: "D.331.1"
objectif: >
  Écrire et exécuter des tests PHPUnit isolés avec RefreshDatabase sur la base de test MySQL : tester la logique métier d'ArticleService (filtrage des articles publiés, recherche par slug) en test unitaire/service et valider les routes publiques, le rendu Blade et le statut 404 en test Feature.
description: >
  Prise en main du trait RefreshDatabase et écriture de tests avec Factories, puis couverture automatisée des couches Service et Contrôleur/Vue du Sprint 1 du Blog des Lauréats.
notions:
  - "Isolation des données avec RefreshDatabase sur base MySQL de test"
  - "Tests d'intégration HTTP et de fonctionnalités ($this->get(), assertOk, assertNotFound, assertSee)"
  - "Tests unitaires de classes isolées (ArticleService : articles publiés vs brouillons)"
livrable: >
  src/tests/Unit/ArticleServiceTest.php, src/tests/Feature/ArticleConsultationTest.php, HelloWorldTest.php et docs/qualite/rapport-dod-sprint-1.md.
travail_a_faire: >
  Créer ArticleServiceTest.php et ArticleConsultationTest.php avec RefreshDatabase et Factories, vérifier les statuts 200 et 404, et exécuter php artisan test.
---
