---
layout: tuto
title: "Installer Laravel et configurer MySQL"
sous_titre: "Comprendre les dossiers Laravel, connecter .env et .env.testing sous MySQL et lancer les migrations"
slug: "installer-laravel-mysql"
slug_domaine: "laravel"
slug_ua: "installation-hello-world-laravel"
permalink: /tutos/installer-laravel-mysql/
tuto_id: "T.321.111"
version: "normal"
ua: "UA.321.11"
type: "tuto-sequence"
etape: 80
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
Avant de coder les pages du **Blog des Lauréats**, nous devons installer **Laravel** dans le dossier `src/` et connecter deux bases de données **MySQL** : une pour le développement et une autre pour les tests automatiques.

**Qu'est-ce que Laravel ?** Laravel est un framework PHP qui aide à créer des applications Web structurées et sécurisées. Il fournit déjà des outils prêts à l'emploi pour gérer les routes (URL), les contrôleurs, les vues HTML et la base de données.

## 2. Notions Essentielles

### 2.1 Les dossiers principaux de Laravel
Un projet Laravel organise les fichiers par rôle :
- `routes/web.php` : liste les adresses (URL) du site.
- `app/Http/Controllers/` : contient les contrôleurs qui traitent chaque demande.
- `resources/views/` : contient les pages HTML écrites avec **Blade**.
- `database/migrations/` : contient les fichiers qui créent les tables dans MySQL.
- `.env` : fichier de configuration locale (nom de la base, utilisateur, mot de passe).

### 2.2 Deux bases MySQL : `.env` et `.env.testing`
Nous utilisons toujours deux bases séparées :
- `blog_laureats` dans `.env` : pour vos tests manuels dans le navigateur.
- `blog_laureats_test` dans `.env.testing` : pour les tests automatiques, afin de ne jamais effacer vos données de travail.

### 2.3 Les migrations de départ
Laravel fournit déjà des tables de base (`users`, `cache`, `jobs`). La commande `php artisan migrate` crée ces tables dans MySQL.

## 3. Pratique & Réalisation Guidée

1. **Étape 1 — Créer le projet Laravel dans `src/` :**
   La commande `composer create-project` télécharge Laravel et toutes ses bibliothèques PHP dans un nouveau dossier `src/`. Vérifiez ensuite les versions installées pour confirmer que PHP 8.5 et Laravel fonctionnent bien ensemble :

```bash
composer create-project laravel/laravel src
cd src
php -v
php artisan --version
```

2. **Étape 2 — Créer les deux bases MySQL :**
   Laravel ne crée pas automatiquement les bases de données MySQL. Dans votre client MySQL (ou phpMyAdmin), créez donc deux bases vides encodées en `utf8mb4_unicode_ci` :
   - `blog_laureats`
   - `blog_laureats_test`

3. **Étape 3 — Configurer `.env` et `.env.testing` :**
   Ces deux fichiers indiquent à Laravel comment se connecter à MySQL sans écrire vos mots de passe dans le code source. Dans `src/.env`, renseignez la connexion MySQL de développement :
 
```conf
DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=blog_laureats
DB_USERNAME=root
DB_PASSWORD=
```

   Créez ensuite `src/.env.testing` (en copiant `.env`) et remplacez `DB_DATABASE` par `blog_laureats_test` pour isoler les tests automatiques :

```conf
APP_ENV=testing
DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=blog_laureats_test
DB_USERNAME=root
DB_PASSWORD=
```

4. **Étape 4 — Lancer les migrations sur les deux bases :**
   Les migrations créent les tables de départ (`users`, `cache`, `jobs`) dans vos bases vides. L'option `--env=testing` demande à Artisan d'utiliser `.env.testing` au lieu de `.env` :

```bash
php artisan migrate
php artisan migrate --env=testing
```

## 4. Livrable attendu
- **Configuration créée :** `src/.env.testing` (le fichier `.env` reste local et n'est pas envoyé sur Git).
- **Critères de validation :**
  - Le dossier `src/` contient le projet Laravel fonctionnel.
  - Les deux bases `blog_laureats` et `blog_laureats_test` contiennent les tables de départ sans erreur.
