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
---

## 1. Contexte & Objectif
Dans le Sprint 0, votre page `/hello` n'utilisait pas de base de données. Dans ce Sprint 1, le **Blog des Lauréats** doit enregistrer des articles dans MySQL.

Vous allez configurer le fichier `.env`, créer la migration `articles` et exécuter la migration pour créer la table.

## 3. Notions Essentielles

### 2.1 Pourquoi utiliser `.env` (et ne pas le mettre dans Git) ?
Le fichier `.env` contient les réglages privés de votre machine : mot de passe MySQL, nom de la base et clé `APP_KEY`.
- On ne met **jamais** `.env` dans Git (il est listé dans `.gitignore`).
- Cela protège vos mots de passe et évite d'écraser la configuration de vos collègues.
- On partage uniquement `.env.example` comme modèle.

### 2.2 Pourquoi une équipe utilise des migrations ?
Sans migrations, chaque développeur crée ses tables à la main dans MySQL. Très vite, les bases deviennent différentes et le code plante chez les collègues.
- Une **migration** est un fichier PHP qui décrit les changements de la base de données.
- Elle est enregistrée dans Git avec le code.
- Toute l'équipe obtient exactement les mêmes tables avec une seule commande : `php artisan migrate`.
- La méthode `up()` crée la table, et la méthode `down()` la supprime en cas d'annulation.

## 4. Pratique & Réalisation Guidée

1. **Étape 1 — Configurer la base `blog_laureats_s1` dans `.env` :**
   Vérifiez dans `src/.env` les lignes de connexion MySQL :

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

```powershell
php artisan make:migration create_articles_table
```

3. **Étape 3 — Définir les colonnes de la table `articles` :**
   Ouvrez le fichier créé dans `src/database/migrations/` et remplacez son contenu par :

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

4. **Étape 4 — Tester immédiatement avec `php artisan migrate` :**
   Lancez la migration et vérifiez la table créée :

```powershell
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
