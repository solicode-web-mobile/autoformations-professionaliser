---
layout: tuto
title: "Comprendre les tests, préparer la base et utiliser RefreshDatabase"
sous_titre: "Séparer la base de test (.env.testing) et réinitialiser les tables avec RefreshDatabase"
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
livrable_sprint: "src/.env.testing"
---

## 1. Contexte & Objectif
Dans le Sprint 0, vous avez exécuté des tests sans base de données. Dans ce Sprint 1, vos pages lisent et filtrent des données dans MySQL.
Vous allez configurer une base de test séparée dans `src/.env.testing` et comprendre le rôle du trait `RefreshDatabase`.

## 2. Fichiers de départ
- `src/phpunit.xml` : définit l'environnement `testing` et la base MySQL de test du Sprint 1.
- `src/.env.testing.example` : modèle de configuration dédié aux tests automatisés.

## 3. Notions Essentielles

### 3.1 À quoi servent les tests automatisés et quels sont leurs 2 types ?
Un **test automatisé** vérifie en quelques secondes que votre code fonctionne toujours après une modification, sans tout retester à la main dans le navigateur.
On utilise 2 types de tests :
- **Test Unitaire :** vérifie une seule classe ou méthode isolée (ex. un `CatalogueService`).
- **Test Feature :** simule une requête HTTP complète, de la route jusqu'au HTML affiché.

### 3.2 Pourquoi séparer la base de test et générer sa propre `APP_KEY` ?
Vos tests créent, modifient et suppriment des lignes en base. Ils ne doivent **jamais** toucher à votre base de développement (ex. `bdd_bibliotheque`).
- **Base dédiée :** le fichier `.env.testing` et `phpunit.xml` pointent vers une base séparée (ex. `bdd_bibliotheque_test`).
- **Clé `APP_KEY` dédiée :** Laravel chiffre les sessions et cookies lors des tests HTTP. Il faut donc générer une clé `APP_KEY` propre à l'environnement `testing` pour éviter l'erreur `MissingAppKeyException`.

### 3.3 Comment fonctionne le trait `RefreshDatabase` ?
Avant de lancer la suite de tests, `RefreshDatabase` exécute les migrations sur la base de test. Ensuite, après **chaque** test, il annule automatiquement les insertions réalisées pendant ce test.

![Isolation des tests : Base dédiée et RefreshDatabase]({{ '/images-tutos/tdd/T.331.121/isolation-refresh-database.svg' | relative_url }})

Grâce à ce mécanisme, le **Test 2** repart toujours d'une base propre et ne dépend jamais du **Test 1**.

## 4. Pratique & Réalisation Guidée

1. **Étape 1 — Vérifier `src/phpunit.xml` et créer `src/.env.testing` :**
   Vérifiez que `src/phpunit.xml` définit `<env name="DB_DATABASE" value="blog_laureats_s1_test"/>`. Ensuite, depuis `src/`, copiez le fichier exemple et générez la clé `APP_KEY` de test :

```bash
cp .env.testing.example .env.testing
php artisan key:generate --env=testing
```

2. **Étape 2 — Adapter vos identifiants MySQL dans `src/.env.testing` :**
   Ouvrez `src/.env.testing` et renseignez `DB_USERNAME` et `DB_PASSWORD` si votre serveur MySQL utilise un mot de passe :

```ini
DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=blog_laureats_s1_test
DB_USERNAME=root
DB_PASSWORD=
```

3. **Étape 3 — Créer et migrer la base de test `blog_laureats_s1_test` :**
   Si Laravel vous demande de créer la base `blog_laureats_s1_test`, tapez `yes` puis validez :

```bash
php artisan migrate --env=testing
```

4. **Étape 4 — Vérifier immédiatement l'environnement PHPUnit :**

```bash
php artisan test
```

## 5. Livrable attendu
- **Fichier configuré :** `src/.env.testing` (avec `APP_KEY` générée et `DB_DATABASE=blog_laureats_s1_test`).
- **Résultat vérifié :** `php artisan test` exécute les tests existants sans erreur `MissingAppKeyException` ni modification de `blog_laureats_s1`.

## 6. Glossaire
- **Test Unitaire :** test rapide qui vérifie une classe ou une méthode isolée.
- **Test Feature :** test qui simule une requête HTTP complète et vérifie la réponse retournée.
- **Base de test (`.env.testing`) :** configuration séparée qui protège la base de développement pendant les tests.
- **`RefreshDatabase` :** trait Laravel qui exécute les migrations de test et annule les données ajoutées après chaque test.
