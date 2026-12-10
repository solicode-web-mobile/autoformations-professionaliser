---
title: "Premiers Tests Automatisés PHPUnit (Hello World)"
layout: ua
code: "UA.331.11"
slug: "premiers-tests-phpunit"
maturite: "ua-lab-non_guidee"
ordre: 7
competence: "C.331"
domaine: "D.331.1"
objectif: >
  Configurer l'environnement de tests PHPUnit sur une base MySQL dédiée (.env.testing), comprendre la distinction entre test unitaire et test Feature HTTP, écrire le test HelloWorldTest validant la route /hello et exécuter la suite complète via Artisan.
description: >
  Découverte de l'anatomie d'un test PHPUnit sous Laravel (Unit vs Feature) et du motif Arrange-Act-Assert, puis couverture automatisée de la page Hello World du Blog des Lauréats sur la base blog_laureats_test.
notions:
  - "Assertions PHPUnit et structure Arrange-Act-Assert (assertStatus, assertSee)"
  - "Exécution de la suite de tests avec Artisan (php artisan test)"
  - "Tests d'intégration HTTP et de fonctionnalités ($this->get('/hello'))"
livrable: >
  Tests src/tests/Unit/ExampleTest.php, src/tests/Feature/HelloWorldTest.php et validation dans sprints/pv-review-0.md.
travail_a_faire: >
  Vérifier .env.testing sur blog_laureats_test, écrire HelloWorldTest.php validant le statut 200 et le contenu de /hello, et exécuter php artisan test.
---
