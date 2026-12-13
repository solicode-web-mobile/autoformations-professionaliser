---
layout: tuto
title: "Création du prompt-front-end & Entraînement Live Coding"
sous_titre: "Concevoir le prompt prompt-front-end et s'entraîner à reproduire la tranche verticale en 40 minutes"
slug: "creation-prompt-front-end"
slug_domaine: "laravel"
slug_ua: "services-controleurs-vues-blade"
permalink: /tutos/creation-prompt-front-end/
tuto_id: "T.321.134"
version: "normal"
ua: "UA.321.13"
type: "tuto-atelier"
etape: 1082
nav_order: 3
branche: "sprint1"
---

## 1. Contexte & Enjeux
En plus du back-end, vous devez savoir générer des gabarits Blade propres avec Tailwind CSS et reproduire une tranche verticale complète en moins de 40 minutes pour l'épreuve de Live Coding.

Cet atelier vous fait créer le prompt `prompt-front-end.prompt.md` et réaliser un entraînement chronométré sur votre **Projet Technique individuel**.

## 2. Ce que vous devez apprendre
- Structurer un prompt **RIO** pour générer un layout maître Blade, une vue de détail et une page 404.
- Imposer le style Tailwind CSS mobile-first sans aucun CSS inline (`style="..."`).
- Réaliser une tranche verticale complète (Service, Contrôleur, Route, Blade, 404) en moins de 40 minutes sans assistance.

## 3. Travail à faire
Ancrez vos tests et votre entraînement sur votre **Projet Technique individuel** (la solution de référence du formateur dans `solution-ua-lab/` illustre le cas modèle **TodoList**, sans format Slide).

1. **Étape 1 — Rédiger `prompt-front-end.prompt.md` (RIO) :** Définissez le rôle (Développeur Frontend Laravel & Tailwind), l'entrée `[ENTITE_METIER]`, la sortie Blade et les contraintes négatives (zéro CSS inline, mobile-first).
2. **Étape 2 — S'entraîner au Live Coding (40 min chrono) :**
   - 00–10 min : coder le Service et déclarer la route.
   - 10–20 min : développer le contrôleur mince avec injection IoC et `abort(404)`.
   - 20–35 min : composer le layout maître Blade et la vue détaillée.
   - 35–40 min : vérifier les cas 200 et 404 dans le navigateur.
3. **Étape 3 — Consigner le bilan :** Notez votre temps et vos points d'attention dans `decouvrir-creation-prompt-front-end.md`.

## 4. Pistes de recherche active
- Comment structurer un layout maître Blade responsive avec `@yield('content')` ?
- Comment éviter le CSS inline tout en gardant un design propre avec Tailwind CSS ?
- Quelles étapes prennent le plus de temps lors du Live Coding de 40 minutes ?

## 5. Livrables attendus & Critères de validation
- **Livrables apprenant :**
  - `tutoriels/laravel/services-controleurs-vues-blade/creation-prompt-front-end/prompt-front-end.prompt.md`
  - `tutoriels/laravel/services-controleurs-vues-blade/creation-prompt-front-end/decouvrir-creation-prompt-front-end.md`
- **Critères de validation :**
  - Le prompt génère des vues Blade valides sans CSS inline.
  - L'entraînement au Live Coding est réussi en moins de 40 minutes sans assistance.
  - Les scénarios 200 et 404 fonctionnent dans le navigateur.

## 6. Glossaire
- **Tranche verticale :** Petite fonctionnalité complète qui traverse toutes les couches (Route ➔ Contrôleur ➔ Service ➔ Vue).
- **CSS inline :** Style écrit directement dans l'attribut HTML `style="..."` au lieu de classes Tailwind.
