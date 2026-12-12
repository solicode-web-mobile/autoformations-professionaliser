---
title: "Projet Technique — Somme de deux variables (x et y) avec Test PHPUnit"
layout: prototype
code: "Prototype 0"
session: "S0"

travail_a_faire: >
  Réaliser en autonomie (sans IA générative) un premier exercice complet sous Laravel et PHPUnit : calculer et afficher la **somme de deux variables `x` et `y`** avec un test automatique.

  1. **Route et Contrôleur :** Créer une route (ex. `/somme/{x}/{y}`) reliée à un contrôleur qui calcule la somme `$x + $y` et l'envoie à une vue Blade.

  2. **Vue Blade :** Créer la vue Blade avec Tailwind CSS pour afficher les valeurs `x`, `y` et le résultat de la somme.

  3. **Test automatique PHPUnit :** Écrire un test Feature PHPUnit qui appelle la route avec deux valeurs (ex. `/somme/3/5`) et vérifie le statut HTTP `200` et le résultat (`8`), puis exécuter `php artisan test`.

livrable:
  - "Route et contrôleur Laravel pour calculer la somme de `x` et `y`"
  - "Vue Blade affichant `x`, `y` et leur somme"
  - "Test Feature PHPUnit au vert (`php artisan test`)"

live_coding:
  titre: "Épreuve Certificative : Live Coding (40 min)"
  duree: 40
  modalite: "Individuel, 40 minutes sans assistance (ni IA, ni internet)"
  support: "Prototype 0 — Somme de deux variables (x et y) avec Test"
  objectif: "Refaire en autonomie le travail de Prototype 0 : créer la route, le contrôleur, la vue Blade et le test PHPUnit pour la somme de deux variables `x` et `y`."
  exclusions: "Aucune analyse préalable, aucun diagramme, aucun backlog."
---
