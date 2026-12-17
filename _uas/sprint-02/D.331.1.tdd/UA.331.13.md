---
title: "Tests automatisés PHPUnit : Services, Filtrage Accueil et CRUD Catégories"
layout: ua
code: "UA.331.13"
slug: "tests-phpunit-categories-filtrage"
type: "ua-tuto"
ordre: 6
competence: "C.331"
domaine: "D.331.1"
objectif: >
  Isoler la base blog_laureats_s2_test et valider avec PHPUnit les services (CategoryServiceTest, ArticleServiceTest), le carrousel/filtrage (HomeFilteringTest) et le CRUD admin (AdminCategoryCrudTest) jusqu'à 27 tests au vert.
description: >
  Isoler la base blog_laureats_s2_test et valider avec PHPUnit les services (CategoryServiceTest, ArticleServiceTest), le carrousel/filtrage (HomeFilteringTest) et le CRUD admin (AdminCategoryCrudTest) jusqu'à 27 tests au vert.
notions:
  - "Isolation des données avec RefreshDatabase : Exécuter tous les tests du Sprint 2 sur la base dédiée blog_laureats_s2_test sans altérer blog_laureats_s2."
  - "Tests unitaires de classes isolées : Tester la génération de slug unique, le tri vedette, le filtrage par slug et le blocage DomainException."
  - "Tests d'intégration HTTP et de fonctionnalités : Simuler GET, POST, PUT et DELETE avec assertRedirect, assertSessionHas et assertDatabaseHas."
---
