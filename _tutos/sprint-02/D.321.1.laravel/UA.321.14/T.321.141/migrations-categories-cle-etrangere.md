---
layout: tuto
title: "Créer la table categories et ajouter category_id sur articles"
sous_titre: "Configurer blog_laureats_s2, créer les 2 migrations (avec restrictOnDelete) et exécuter migrate"
slug: "migrations-categories-cle-etrangere"
slug_domaine: "laravel"
slug_ua: "migrations-relations-eloquent-categories"
permalink: /tutos/migrations-categories-cle-etrangere/
tuto_id: "T.321.141"
version: "normal"
ua: "UA.321.14"
type: "tuto-sequence"
etape: 2080
nav_order: 1
branche: "sprint2"
livrable_sprint: "src/database/migrations/2026_12_09_210100_add_category_id_to_articles_table.php"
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
Le modèle UML de l'Itération 2 prévoit de classer chaque article du **Blog des Lauréats** dans une catégorie.

Vous allez configurer la base MySQL du Sprint 2 (`blog_laureats_s2`), créer la migration de la table `categories`, puis ajouter la clé étrangère `category_id` sur `articles` avec la protection `restrictOnDelete()`.

## 2. Fichiers de départ
- `docs/conception/uml-classes-iteration-2.md` *(attributs de `Category` et règle `restrictOnDelete`)*.
- La migration `create_articles_table` créée au Sprint 1 dans `src/database/migrations/`.

## 3. Notions Essentielles

### 3.1 Ordre chronologique des migrations (`parent` puis `enfant`)
Laravel exécute les fichiers de migration dans l'ordre exact de leur **horodatage** (`YYYY_MM_DD_HHMMSS_...`).
Quand deux tables sont reliées :
1. On crée d'abord la **table parent** (`categories`), qui existe de façon autonome.
2. On modifie ensuite la **table enfant** (`articles`) pour y ajouter la référence vers le parent.

Si la table parent n'existe pas encore, MySQL refuse de créer la clé étrangère.

### 3.2 Clé étrangère `foreignId()->constrained()->restrictOnDelete()` et `down()`
Une **clé étrangère** relie une ligne d'une table enfant à une ligne d'une table parent. Avec `restrictOnDelete()`, MySQL bloque la suppression d'une catégorie qui contient encore au moins un article.

**Exemple simplifié (Blog — table `articles` reliée à `categories`) :**

```php
public function up(): void
{
    Schema::table('articles', function (Blueprint $table) {
        $table->foreignId('category_id')
            ->nullable()
            ->constrained()
            ->restrictOnDelete();
    });
}

public function down(): void
{
    Schema::table('articles', function (Blueprint $table) {
        $table->dropConstrainedForeignId('category_id');
    });
}
```

- `nullable()` permet d'ajouter la colonne sans erreur même si la table contient déjà des articles.
- `constrained()` relie automatiquement `category_id` à la colonne `id` de la table `categories`.
- Dans `down()`, `dropConstrainedForeignId()` supprime d'abord la contrainte MySQL puis la colonne, afin que `migrate:rollback` fonctionne sans erreur.

## 4. Pratique & Réalisation Guidée

1. **Étape 1 — Configurer la base du Sprint 2 dans `src/.env` :** Créez la base MySQL `blog_laureats_s2` (UTF-8 `utf8mb4_unicode_ci`) si nécessaire, puis mettez à jour le nom de la base dans `src/.env` :

```ini
DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=blog_laureats_s2
DB_USERNAME=root
DB_PASSWORD=
```

2. **Étape 2 — Générer et écrire la migration `create_categories_table` :** Dans le dossier `src/`, générez la migration :

```bash
php artisan make:migration create_categories_table
```

Complétez le fichier créé dans `src/database/migrations/` avec les colonnes prévues par le diagramme de classes :

```php
<?php

use Illuminate\Database\Migrations\Migration;
use Illuminate\Database\Schema\Blueprint;
use Illuminate\Support\Facades\Schema;

return new class extends Migration
{
    public function up(): void
    {
        Schema::create('categories', function (Blueprint $table) {
            $table->id();
            $table->string('name', 100)->unique();
            $table->string('slug', 120)->unique();
            $table->string('color', 30)->default('indigo');
            $table->text('description')->nullable();
            $table->timestamps();
        });
    }

    public function down(): void
    {
        Schema::dropIfExists('categories');
    }
};
```

3. **Étape 3 — Générer et écrire la migration `add_category_id_to_articles_table` :** Dans `src/`, générez la seconde migration (avec un horodatage postérieur à la première) :

```bash
php artisan make:migration add_category_id_to_articles_table --table=articles
```

Ajoutez la clé étrangère avec `restrictOnDelete()` et son annulation dans `down()` :

```php
<?php

use Illuminate\Database\Migrations\Migration;
use Illuminate\Database\Schema\Blueprint;
use Illuminate\Support\Facades\Schema;

return new class extends Migration
{
    public function up(): void
    {
        Schema::table('articles', function (Blueprint $table) {
            $table->foreignId('category_id')
                ->nullable()
                ->after('id')
                ->constrained()
                ->restrictOnDelete();
        });
    }

    public function down(): void
    {
        Schema::table('articles', function (Blueprint $table) {
            $table->dropConstrainedForeignId('category_id');
        });
    }
};
```

4. **Étape 4 — Vérifier immédiatement les migrations et le rollback :** Exécutez les migrations, testez l'annulation des 2 dernières migrations puis réappliquez-les :

```bash
php artisan migrate
php artisan migrate:status
php artisan migrate:rollback --step=2
php artisan migrate
```

Vérifiez que toutes les lignes s'affichent en `Ran` sans erreur SQL.

## 5. Livrable attendu
- **Fichiers créés :**
  - `src/database/migrations/2026_12_09_210000_create_categories_table.php` ([référence]({{ site.depot_imitation_url }}/blob/main/sprint-02/src/database/migrations/2026_12_09_210000_create_categories_table.php))
  - `src/database/migrations/2026_12_09_210100_add_category_id_to_articles_table.php` ([référence]({{ site.depot_imitation_url }}/blob/main/sprint-02/src/database/migrations/2026_12_09_210100_add_category_id_to_articles_table.php))

## 6. Glossaire
- **Clé étrangère (`foreignId`) :** Colonne d'une table qui stocke l'identifiant d'une ligne appartenant à une autre table.
- **`restrictOnDelete()` :** Contrainte MySQL qui interdit de supprimer une ligne parent si des lignes enfants y sont encore liées.
- **`dropConstrainedForeignId()` :** Méthode Laravel qui retire d'abord la contrainte étrangère puis la colonne associée lors d'un rollback.
