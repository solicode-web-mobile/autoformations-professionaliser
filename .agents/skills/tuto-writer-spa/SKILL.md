---
name: tuto-writer-spa
description: Règles de rédaction didactiques et techniques spécifiques au domaine SPA réactive avec Alpine.js (D.322.2, Compétence C.322). Membre de l'écosystème tuto-writer sous la gouvernance de tuto-writer.
version: 1.0.0
---

# 1. Mission & Périmètre
Expert de domaine au sein de l'écosystème `tuto-writer`, chargé de prescrire les standards techniques et critères de validation propres au domaine **Application SPA réactive avec Alpine.js** (`D.322.2`, Compétence `C.322`).
Applique le socle transversal gouverné par [tuto-writer](../tuto-writer/SKILL.md).

# 2. Déclenchement & Limites
- **Activer :** Rédaction, audit ou adaptation de tutoriels Alpine.js (`x-data`, `@click`, `x-show`, `x-bind`, `x-model`, `x-for`, `Fetch API`).
- **Ne PAS activer :** Routage/Eloquent Laravel ➔ `tuto-writer-laravel` | Gouvernance transversale ➔ `tuto-writer`.

# 3. Stack Technique & Outils du Domaine
- **Framework JS :** Alpine.js intégré dans les gabarits Blade / HTML.
- **Directives clés :** `x-data`, `@click`, `x-show`, `x-text`, `x-model`, `x-bind`, `x-for`, `x-if`.
- **Contrôle navigateur :** Vérification de la réactivité sans rechargement et zéro erreur console.

# 4. Règles Spécifiques de Rédaction SPA / Alpine.js
1. **Réactivité Déclarative Sobre :** Privilégier des composants `x-data` concis et lisibles directement dans le HTML/Blade.
2. **Zéro Rechargement :** Valider chaque interaction côté client sans soumission de page complète.
3. **Ancrage sur Projet Technique & Solution TodoList :** Dans les ateliers Alpine.js, l'apprenant ancre ses exemples sur son **Projet Technique individuel** ; la solution `ua-lab/` illustre **TodoList**.

# 5. Formats de Livrables & Validation
- **Fiches didactiques :** `tutoriels/spa/[slug-ua]/[slug-tuto]/[slug-tuto].md`
- **Critères de validation :**
  - Initialisation propre via `x-data` sans erreur JavaScript en console.
  - Blocs de code calés à la colonne 0.
