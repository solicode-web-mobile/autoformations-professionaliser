---
layout: tuto
title: "Ajouter un composant interactif Alpine.js sur /hello"
sous_titre: "Intégrer x-data, @click et x-show dans la vue hello.blade.php du Blog des Lauréats"
slug: "composant-interactif-hello-world"
slug_domaine: "spa"
slug_ua: "initiation-alpine-hello-world"
permalink: /tutos/composant-interactif-hello-world/
tuto_id: "T.322.212"
version: "normal"
ua: "UA.322.21"
maturite: "projet"
type: "tuto-tache"
etape: 17
nav_order: 2
simplified: true
en_construction: false
branche: "sprint0"
statut_realisation: "a_realiser"
---

## 1. Prérequis
- **Base requise :** Directives de base d'Alpine.js (`x-data`, `@click`, `x-show`).
- **Prérequis de projet :** Route `/hello` fonctionnelle dans `src/resources/views/hello.blade.php` sur la branche `sprint0`.

## 2. Travail à Faire
Intégrez Alpine.js dans `src/resources/views/hello.blade.php` et ajoutez un composant interactif permettant de basculer l'affichage des détails techniques ou d'incrémenter un compteur de vérification sans recharger la page. Documentez ce comportement dans `docs/conception/ui-kit.md`.

## 3. Étapes de Réalisation
1. **Étape 1 — Charger Alpine.js dans `hello.blade.php` :**
   Ajoutez le script Alpine.js (via Vite ou CDN avec `defer`) dans l'en-tête de `src/resources/views/hello.blade.php`.
2. **Étape 2 — Ajouter le bloc réactif `x-data` :**
   Ajoutez un conteneur interactif avec état local (`open: false`, `count: 0`), un bouton `@click` et une zone d'information pilotée par `x-show` :

```html
<div x-data="{ open: false, count: 0 }" class="mt-6 p-4 border rounded-lg">
  <button @click="open = !open; count++" class="px-4 py-2 bg-blue-600 text-white rounded">
    Tester l'interaction (<span x-text="count"></span>)
  </button>
  <p x-show="open" class="mt-3 text-sm text-gray-700">
    Alpine.js est actif sur la page Hello World.
  </p>
</div>
```

3. **Étape 3 — Tester dans le navigateur et documenter :**
   Ouvrez `http://127.0.0.1:8000/hello`, cliquez sur le bouton et vérifiez l'absence d'erreur dans la console du navigateur. Ajoutez le composant à `docs/conception/ui-kit.md`.

## 4. Livrables & Critères de Validation
- **Livrables attendus :**
  - `src/resources/views/hello.blade.php`
  - `docs/conception/ui-kit.md`
- **Critères de validation :**
  - [ ] Le composant s'initialise avec `x-data` sans erreur JavaScript en console.
  - [ ] Le clic (`@click`) met à jour le compteur et affiche/masque le message sans rechargement.
