---
layout: tuto
title: "Création du prompt-back-end"
sous_titre: "Concevoir le prompt d'ingénierie prompt-back-end pour générer la couche service, le contrôleur mince et les routes"
slug: "creation-prompt-back-end"
slug_domaine: "laravel"
slug_ua: "services-controleurs-vues-blade"
permalink: /tutos/creation-prompt-back-end/
tuto_id: "T.321.133"
version: "normal"
ua: "UA.321.13"
type: "tuto-atelier"
etape: 1009
nav_order: 2
branche: "sprint1"
---

## 1. Contexte & Enjeux
Un bon prompt réutilisable permet de générer rapidement la couche back-end d'une entité métier (Service, Contrôleur mince, Route et gestion 404) sans oublier les règles de qualité du projet.

Cet atelier vous fait concevoir et tester le prompt `prompt-back-end.prompt.md` selon la méthode **RIO** (Rôle, Instruction, Output) sur votre **Projet Technique individuel**.

## 2. Ce que vous devez apprendre
- Structurer un prompt selon la méthode **RIO** avec des contraintes négatives claires.
- Générer une classe Service typée en PHP qui encapsule l'accès aux données.
- Générer un contrôleur HTTP mince avec injection IoC et erreur `abort(404)`.
- Déclarer une route web nommée avec contrainte explicite.

## 3. Travail à faire
Ancrez vos tests de prompt sur votre **Projet Technique individuel** (la solution de référence du formateur dans `solution-ua-lab/` illustre le cas modèle **TodoList**, sans format Slide).

1. **Étape 1 — Définir le Rôle et l'Instruction (RIO) :** Rédigez la persona (Développeur Backend Laravel) et la consigne prenant une entité `[ENTITE_METIER]` en entrée.
2. **Étape 2 — Fixer l'Output et les contraintes négatives :** Exigez des fichiers PHP complets et typés, zéro requête SQL/Eloquent dans le contrôleur et zéro bavardage.
3. **Étape 3 — Tester le prompt :** Exécutez votre prompt sur une entité de votre Projet Technique et vérifiez le code PHP généré.

## 4. Pistes de recherche active
- Pourquoi ajouter des contraintes négatives explicites dans un prompt d'architecture ?
- Comment vérifier qu'un contrôleur généré par l'IA reste bien un contrôleur mince ?
- Quel typage PHP (`?array`, `Collection`, `Model`) demander pour les méthodes d'un Service ?

## 5. Livrables attendus & Critères de validation
- **Livrable apprenant :** `tutoriels/laravel/services-controleurs-vues-blade/creation-prompt-back-end/prompt-back-end.prompt.md`
- **Critères de validation :**
  - Le prompt suit la méthode RIO avec contraintes négatives explicites.
  - Testé sur une entité métier, il génère un code PHP backend valide.
  - La séparation entre contrôleur mince et classe service est respectée.

## 6. Glossaire
- **Méthode RIO :** Format de prompt structuré en trois parties : Rôle, Instruction, Output.
- **Contrainte négative :** Règle qui interdit explicitement à l'IA certains comportements ou choix techniques.
