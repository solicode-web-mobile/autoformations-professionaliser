---
layout: tuto
title: "Découvrir PHPUnit et vérifier la configuration de test"
sous_titre: "Comprendre les tests Unit et Feature, le modèle Arrange-Act-Assert et lancer php artisan test"
slug: "decouverte-phpunit-assertions"
slug_domaine: "tdd"
slug_ua: "premiers-tests-phpunit"
permalink: /tutos/decouverte-phpunit-assertions/
tuto_id: "T.331.111"
version: "normal"
ua: "UA.331.11"
type: "tuto-sequence"
etape: 100
nav_order: 1
data_code_depart: ""
data_code_solution: ""
---

<script>
  window.pageData = {
    code_depart: {{ page.data_code_depart | jsonify }},
    code_solution: {{ page.data_code_solution | jsonify }}
  };
</script>

## 1. Contexte & Objectif
Tester une page à la main dans le navigateur prend du temps et risque d'oublier des erreurs. Avec **PHPUnit** (déjà intégré dans Laravel), nous écrivons des tests automatiques qui vérifient nos pages en quelques secondes.

## 2. Notions Essentielles

### 2.1 Tests `Unit` vs Tests `Feature`
Dans `src/tests/`, il existe deux dossiers :
- `tests/Unit/` : teste une petite fonction ou classe isolée (sans requête HTTP ni base de données).
- `tests/Feature/` : simule une vraie requête HTTP (ex. ouvrir `/hello`) et vérifie la réponse complète.

### 2.2 Le modèle Arrange - Act - Assert
Chaque test suit 3 étapes claires :
1. **Arrange (Préparer) :** préparer les données nécessaires au test.
2. **Act (Agir) :** exécuter l'action à tester (ex. `$response = $this->get('/hello');`).
3. **Assert (Vérifier) :** contrôler le résultat avec des assertions (`assertStatus(200)`, `assertSee('...')`).

### 2.3 La base de test `.env.testing`
Quand vous lancez `php artisan test`, Laravel lit automatiquement `src/.env.testing` et utilise la base `blog_laureats_test`. Vos données de développement dans `blog_laureats` restent protégées.

## 3. Pratique & Réalisation Guidée

1. **Étape 1 — Vérifier `src/.env.testing` :**
   Ouvrez `src/.env.testing` et contrôlez que `DB_DATABASE=blog_laureats_test` est bien configuré.

2. **Étape 2 — Lire le test de base `src/tests/Unit/ExampleTest.php` :**
   Vérifiez le contenu de `src/tests/Unit/ExampleTest.php` :

```php
<?php

namespace Tests\Unit;

use PHPUnit\Framework\TestCase;

class ExampleTest extends TestCase
{
    public function test_that_true_is_true(): void
    {
        $this->assertTrue(true);
    }
}
```

3. **Étape 3 — Lancer les tests existants :**
   Depuis le dossier `src/`, exécutez :

```bash
php artisan test
```

## 4. Livrable attendu
- **Code source sous `src/` :** `src/tests/Unit/ExampleTest.php` et `src/.env.testing` vérifiés.
- **Critères de validation :**
  - `php artisan test` utilise `blog_laureats_test` et passe au vert sans erreur.
