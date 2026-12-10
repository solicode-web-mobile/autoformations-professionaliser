---
layout: tuto
title: "Écrire et exécuter HelloWorldTest sous PHPUnit"
sous_titre: "Tester automatiquement la route /hello sur la base blog_laureats_test"
slug: "test-feature-hello-world"
slug_domaine: "tdd"
slug_ua: "premiers-tests-phpunit"
permalink: /tutos/test-feature-hello-world/
tuto_id: "T.331.112"
version: "normal"
ua: "UA.331.11"
maturite: "projet"
type: "tuto-tache"
etape: 19
nav_order: 2
simplified: true
en_construction: false
branche: "sprint0"
statut_realisation: "a_realiser"
---

## 1. Prérequis
- **Base requise :** Motif Arrange-Act-Assert et commandes `php artisan test`.
- **Prérequis de projet :** Route `/hello` fonctionnelle et fichier `src/.env.testing` configuré sur `blog_laureats_test`.

## 2. Travail à Faire
Vérifiez `src/tests/Unit/ExampleTest.php`, créez le test Feature `src/tests/Feature/HelloWorldTest.php` pour valider la route `/hello` (statut 200 et contenu attendu), puis exécutez toute la suite de tests avec Artisan.

## 3. Étapes de Réalisation
1. **Étape 1 — Vérifier la configuration de test :**
   Contrôlez que `src/.env.testing` pointe bien vers la base `blog_laureats_test`.
2. **Étape 2 — Générer `HelloWorldTest` :**
   Placez-vous dans `src/` et générez le test Feature :

```bash
php artisan make:test HelloWorldTest
```

3. **Étape 3 — Écrire le test de la route `/hello` :**
   Ouvrez `src/tests/Feature/HelloWorldTest.php` et vérifiez le statut HTTP 200 ainsi que la présence du texte attendu :

```php
public function test_hello_world_route_returns_successful_response(): void
{
    $response = $this->get('/hello');

    $response->assertStatus(200);
    $response->assertSee('Laravel');
}
```

4. **Étape 4 — Exécuter la suite complète :**
   Lancez Artisan et vérifiez que tous les tests passent au vert :

```bash
php artisan test
```

## 4. Livrables & Critères de Validation
- **Livrables attendus :**
  - `src/tests/Unit/ExampleTest.php`
  - `src/tests/Feature/HelloWorldTest.php`
- **Critères de validation :**
  - [ ] Les tests s'exécutent uniquement sur `blog_laureats_test`.
  - [ ] `HelloWorldTest` valide le statut HTTP 200 et le contenu de `/hello`.
  - [ ] `php artisan test` passe à 100 % au vert sans erreur.
