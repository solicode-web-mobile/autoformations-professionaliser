---
layout: tuto
title: "Comprendre les tests, préparer la base et utiliser RefreshDatabase"
sous_titre: "Séparer la base de test et réinitialiser les tables avant chaque test PHPUnit"
slug: "refresh-database-et-isolation"
slug_domaine: "tdd"
slug_ua: "tests-unitaires-feature-couches"
permalink: /tutos/refresh-database-et-isolation/
tuto_id: "T.331.121"
version: "normal"
ua: "UA.331.12"
type: "tuto-sequence"
etape: 1100
nav_order: 1
branche: "sprint1"
---

## 1. Contexte & Objectif
Dans le Sprint 0, vous avez écrit `HelloWorldTest` sans base de données. Dans ce Sprint 1, vos pages lisent des articles dans MySQL.
Vous allez comprendre à quoi servent les tests automatisés, préparer `.env.testing` et comprendre le rôle de `RefreshDatabase`.

## 3. Notions Essentielles

### 2.1 À quoi servent les tests automatisés et quels sont leurs 2 types ?
Un **test automatisé** vérifie en quelques secondes que votre code fonctionne toujours après une modification, sans tout tester à la main dans le navigateur.
On utilise 2 types de tests :
- **Test Unitaire (`tests/Unit/`) :** teste une seule classe ou méthode isolée (ex. `ArticleService`).
- **Test Feature (`tests/Feature/`) :** teste une page complète, de la route HTTP jusqu'au HTML affiché.

### 2.2 Pourquoi séparer la base de test et utiliser `RefreshDatabase` ?
- **Base dédiée (`blog_laureats_s1_test`) :** les tests ne doivent jamais effacer vos vrais articles de développement (`blog_laureats_s1`).
- **Ce que fait `RefreshDatabase` :** avant d'exécuter les tests, Laravel crée les tables dans `blog_laureats_s1_test`. Ensuite, après **chaque** test, il annule les ajouts pour remettre la base à zéro. Ainsi, un test ne gêne jamais le test suivant.

## 4. Pratique & Réalisation Guidée

1. **Étape 1 — Créer `.env.testing` et générer sa clé `APP_KEY` :**
   Dans `src/`, exécutez :

```powershell
cp .env.testing.example .env.testing
php artisan key:generate --env=testing
```

2. **Étape 2 — Créer la base de test et lancer les migrations :**

```powershell
php artisan migrate --env=testing
```

3. **Étape 3 — Tester immédiatement l'environnement PHPUnit :**

```powershell
php artisan test
```

## 5. Livrable attendu
- **Fichier configuré :** `src/.env.testing` (avec `DB_DATABASE=blog_laureats_s1_test` et `APP_KEY` générée)
- **Résultat vérifié :** `php artisan test` exécute les tests existants sans erreur `MissingAppKeyException` ni erreur MySQL.

## 6. Glossaire
- **Test Unitaire (`tests/Unit/`) :** test rapide qui vérifie une classe ou une méthode isolée.
- **Test Feature (`tests/Feature/`) :** test qui simule une requête HTTP complète et vérifie la réponse retournée.
- **`RefreshDatabase` :** trait Laravel qui réinitialise la base de test après chaque test pour garantir leur indépendance.
