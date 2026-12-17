---
layout: tuto
title: "Configurer MySQL et créer la migration articles"
sous_titre: "Connecter Laravel à MySQL via .env et créer la table articles avec une migration"
slug: "migration-articles-mysql"
slug_domaine: "laravel"
slug_ua: "eloquent-migrations-seeder"
permalink: /tutos/migration-articles-mysql/
tuto_id: "T.321.121"
version: "normal"
ua: "UA.321.12"
type: "tuto-sequence"
etape: 1060
nav_order: 1
branche: "sprint1"
livrable_sprint: "src/database/migrations/2026_12_09_160000_create_articles_table.php"
---

## 1. Contexte & Objectif
Dans le Sprint 0, votre page `/hello` n'utilisait pas de base de données. Dans ce Sprint 1, le **Blog des Lauréats** doit enregistrer des articles dans MySQL.

À partir du diagramme de classes statique (`docs/conception/uml-classes-iteration-1.md`), vous allez configurer la connexion MySQL, créer la migration `articles` et exécuter la migration.

## 2. Fichiers de départ
- `src/.env` issu du Sprint 0 (pour renseigner la base de données du Sprint 1).
- `docs/conception/uml-classes-iteration-1.md` pour connaître les colonnes à créer.

## 3. Notions Essentielles

### 3.1 Pourquoi utiliser un fichier `.env` (et ne pas le mettre dans Git) ?
Le fichier `.env` contient les réglages privés d'une machine : nom de la base de données, utilisateur, mot de passe et clé secrète de l'application.
- On ne met **jamais** `.env` dans Git (il est ignoré dans `.gitignore`).
- Cela protège vos mots de passe et évite d'écraser les réglages de vos collègues.
- On partage dans Git uniquement un modèle vide appelé `.env.example`.

### 3.2 Pourquoi une équipe utilise des migrations ?
Si chaque développeur crée ses tables à la main dans MySQL, les bases deviennent vite différentes et le code plante chez les collègues.
Une **migration** est un fichier PHP qui décrit les changements de la base de données et reste enregistré dans Git.

```mermaid
flowchart LR
    DEV["Équipe (Git)"] --> MIG["Fichier de migration PHP"]
    MIG --> ART["php artisan migrate"]
    ART --> DB[("Tables MySQL identiques partout")]
```

**Exemple simplifié (table `articles` à 2 colonnes simples) :**
- `up()` crée la table avec ses colonnes de base (`id()`, `string('titre')`, `timestamps()`).
- `down()` supprime la table si on annule la migration (`Schema::dropIfExists('articles')`).

```php
<?php

use Illuminate\Database\Migrations\Migration;
use Illuminate\Database\Schema\Blueprint;
use Illuminate\Support\Facades\Schema;

return new class extends Migration
{
    public function up(): void
    {
        Schema::create('articles', function (Blueprint $table) {
            $table->id();
            $table->string('titre');
            $table->timestamps();
        });
    }

    public function down(): void
    {
        Schema::dropIfExists('articles');
    }
};
```

## 4. Pratique & Réalisation Guidée

1. **Étape 1 — Configurer la base `blog_laureats_s1` dans `src/.env` :**
   Vérifiez les lignes de connexion MySQL dans `src/.env` :

```ini
DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=blog_laureats_s1
DB_USERNAME=root
DB_PASSWORD=
```

2. **Étape 2 — Créer le fichier de migration :**
   Dans `src/`, créez la migration :

```bash
php artisan make:migration create_articles_table
```

3. **Étape 3 — Définir les colonnes de la table `articles` :**
   Ouvrez le fichier créé dans `src/database/migrations/` et complétez les méthodes `up()` et `down()` :

```php
<?php

use Illuminate\Database\Migrations\Migration;
use Illuminate\Database\Schema\Blueprint;
use Illuminate\Support\Facades\Schema;

return new class extends Migration
{
    public function up(): void
    {
        Schema::create('articles', function (Blueprint $table) {
            $table->id();
            $table->string('title');
            $table->string('slug')->unique();
            $table->text('excerpt');
            $table->longText('content');
            $table->string('author_name');
            $table->unsignedSmallInteger('reading_time')->default(1);
            $table->boolean('is_published')->default(true)->index();
            $table->timestamp('published_at')->nullable()->index();
            $table->timestamps();
        });
    }

    public function down(): void
    {
        Schema::dropIfExists('articles');
    }
};
```

   - `id()` : identifiant unique auto-incrémenté.
   - `unique()` sur `slug` : empêche d'avoir deux articles avec la même URL.
   - `index()` : accélère la recherche sur `is_published` et `published_at`.
   - `timestamps()` : ajoute automatiquement `created_at` et `updated_at`.

4. **Étape 4 — Exécuter la migration et vérifier la table :**
   Lancez la migration et contrôlez la structure créée :

```bash
php artisan migrate
php artisan db:table articles
```

## 5. Livrable attendu
- **Fichier créé :** `src/database/migrations/*_create_articles_table.php`
- **Résultat vérifié :** `php artisan db:table articles` affiche toutes les colonnes de la table `articles` dans `blog_laureats_s1`.

## 6. Glossaire
- **`.env` :** fichier local privé qui stocke les paramètres sensibles (base de données, mots de passe, `APP_KEY`), exclu de Git.
- **Migration :** fichier PHP versionné dans Git qui crée ou modifie les tables de la base de données de façon identique pour toute l'équipe.
- **Index (`index()`) :** structure ajoutée sur une colonne pour accélérer les recherches SQL.
