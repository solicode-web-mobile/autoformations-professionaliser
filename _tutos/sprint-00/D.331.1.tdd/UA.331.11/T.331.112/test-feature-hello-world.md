---
layout: tuto
title: "Écrire et exécuter HelloWorldTest sur la route /hello"
sous_titre: "Tester automatiquement le statut HTTP 200 et le contenu affiché par /hello"
slug: "test-feature-hello-world"
slug_domaine: "tdd"
slug_ua: "premiers-tests-phpunit"
permalink: /tutos/test-feature-hello-world/
tuto_id: "T.331.112"
version: "normal"
ua: "UA.331.11"
type: "tuto-sequence"
etape: 101
nav_order: 2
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
Nous allons écrire un test **Feature** (`HelloWorldTest`) qui appelle la route `/hello` du **Blog des Lauréats** et vérifie automatiquement que la page répond bien (statut `200`) et affiche les versions PHP et Laravel.

## 2. Notions Essentielles

### 2.1 Simuler une requête HTTP dans un test Feature
Avec `$this->get('/hello')`, PHPUnit envoie une requête `GET` vers votre application Laravel sans ouvrir de navigateur, et retourne un objet `$response`.

### 2.2 Vérifier le statut et le texte affiché
- `$response->assertStatus(200);` vérifie que la page s'ouvre sans erreur (`HTTP 200 OK`).
- `$response->assertSee('Texte');` vérifie que le texte attendu est bien présent dans la page HTML retournée.

## 3. Pratique & Réalisation Guidée

1. **Étape 1 — Installer et configurer l'extension VS Code `PHPUnit & Pest Test Explorer` :**
   Installez l'extension **`PHPUnit & Pest Test Explorer`** (`recca0120.vscode-phpunit` — [VS Marketplace](https://marketplace.visualstudio.com/items?itemName=recca0120.vscode-phpunit)) dans VS Code, puis ajoutez cette configuration dans `.vscode/settings.json` :

```json
{
    "hide-files.files": [],
    "phpunit.php": "C:\\php_8.5\\php.exe",
    "phpunit.phpunit": "${workspaceFolder}/realisation-globale/src/vendor/bin/phpunit",
    "phpunit.args": [
        "-c",
        "${workspaceFolder}/realisation-globale/src/phpunit.xml"
    ],
    "phpunit.saveBeforeTest": true
}
```

2. **Étape 2 — Générer `HelloWorldTest` :**
   Dans le dossier `src/`, créez le test Feature :

```bash
php artisan make:test HelloWorldTest
```

3. **Étape 3 — Écrire le test de la route `/hello` :**
   Remplacez le contenu de `src/tests/Feature/HelloWorldTest.php` par :

```php
<?php

namespace Tests\Feature;

use Tests\TestCase;

class HelloWorldTest extends TestCase
{
    public function test_hello_world_page_loads_successfully(): void
    {
        $response = $this->get('/hello');

        $response->assertStatus(200);
        $response->assertSee('Blog des Lauréats — Hello World');
        $response->assertSee('Laravel ' . app()->version());
        $response->assertSee('PHP ' . PHP_VERSION);
    }
}
```

4. **Étape 4 — Exécuter toute la suite de tests :**
   Lancez les tests depuis le Test Explorer VS Code (extension `PHPUnit & Pest Test Explorer`) ou en ligne de commande depuis `src/` :

```bash
php artisan test
```

## 4. Livrable attendu
- **Code source sous `src/` :** `src/tests/Feature/HelloWorldTest.php`
- **Résultat de référence du formateur :** [HelloWorldTest.php (solution-imitation-n3)](https://github.com/labs-web/solution-imitation-n3/blob/main/sprint-00/src/tests/Feature/HelloWorldTest.php)
- **Critères de validation :**
  - L'extension `PHPUnit & Pest Test Explorer` (`recca0120.vscode-phpunit`) est installée et configurée dans `.vscode/settings.json`.
  - `HelloWorldTest` vérifie le statut 200 et les textes `Blog des Lauréats — Hello World`, `Laravel` et `PHP`.
  - `php artisan test` (ou le Test Explorer VS Code) passe à 100 % au vert.
