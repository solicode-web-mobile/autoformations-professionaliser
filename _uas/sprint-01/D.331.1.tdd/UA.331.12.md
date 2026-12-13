---
title: "Tests automatiques PHPUnit sur les données et les pages"
layout: ua
code: "UA.331.12"
slug: "tests-unitaires-feature-couches"
type: "ua-lab-non-guide"
ordre: 6
competence: "C.331"
domaine: "D.331.1"
objectif: >
  Vérifier automatiquement avec PHPUnit que les articles publiés s'affichent bien sur les pages et qu'un article absent ou brouillon retourne une erreur 404.
description: >
  Vérifier automatiquement avec PHPUnit que les articles publiés s'affichent bien sur les pages et qu'un article absent ou brouillon retourne une erreur 404.
notions:
  - "Isolation avec RefreshDatabase : Remettre la base de test à zéro avant chaque test."
  - "Tests Feature HTTP : Simuler des requêtes GET et vérifier les statuts 200/404 et le HTML."
  - "Tests unitaires de Service : Vérifier que ArticleService retourne uniquement les articles publiés."
---
