---
name: tuto-writer-tdd
description: Règles de rédaction didactiques et techniques spécifiques au domaine Tests automatisés et TDD avec PHPUnit (D.331.1, Compétence C.331). Membre de l'écosystème tuto-writer sous la gouvernance de tuto-writer.
version: 1.0.0
---

# 1. Mission & Périmètre
Expert de domaine au sein de l'écosystème `tuto-writer`, chargé de prescrire les standards techniques et critères de validation propres au domaine **Tests automatisés et TDD avec PHPUnit** (`D.331.1`, Compétence `C.331`).
Applique le socle transversal gouverné par [tuto-writer](../tuto-writer/SKILL.md).

# 2. Déclenchement & Limites
- **Activer :** Rédaction, audit ou adaptation de tutoriels PHPUnit sous Laravel (tests Unit, tests Feature HTTP, `RefreshDatabase`, Factories, Arrange-Act-Assert, cycle Red-Green-Refactor).
- **Ne PAS activer :** Code applicatif sans test ➔ `tuto-writer-laravel` | Gouvernance transversale ➔ `tuto-writer`.

# 3. Stack Technique & Outils du Domaine
- **Framework de test :** PHPUnit via `php artisan test`.
- **Base de test dédiée :** `.env.testing` sur MySQL (ex : `blog_laureats_test`) avec `RefreshDatabase`.
- **Motif de test :** Arrange - Act - Assert (`assertStatus`, `assertOk`, `assertNotFound`, `assertSee`, `assertDontSee`).

# 4. Règles Spécifiques de Rédaction TDD / PHPUnit
1. **Isolation Stricte :** Toujours exécuter les tests sur `.env.testing` avec `RefreshDatabase` et Factories (jamais sur la base de développement).
2. **Couverture Nominale et Erreur :** Tester systématiquement le cas nominal (HTTP 200) et les cas d'erreur/exclusion (HTTP 404, brouillons).
3. **Ancrage sur Projet Technique & Solution TodoList :** Dans les ateliers PHPUnit, l'apprenant ancre ses exemples sur son **Projet Technique individuel** ; la solution `ua-lab/` illustre **TodoList**.

# 5. Formats de Livrables & Validation
- **Fiches didactiques :** `tutoriels/tdd/[slug-ua]/[slug-tuto]/[slug-tuto].md`
- **Journal CLI :** `tutoriels/tdd/[slug-ua]/[slug-tuto]/[slug-tuto].command.md` (sans commandes Git).
