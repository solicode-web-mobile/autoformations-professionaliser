---
title: "Laravel 13 : Installation, MySQL et Hello World MVC"
layout: ua
code: "UA.321.11"
slug: "installation-hello-world-laravel"
maturite: "ua-lab-non_guidee"
ordre: 5
competence: "C.321"
domaine: "D.321.1"
objectif: >
  Installer et configurer un projet Laravel 13 sous PHP 8.5, connecter deux bases MySQL 8.0 distinctes pour le développement (.env) et les tests (.env.testing), exécuter les migrations initiales et livrer une page Hello World (/hello) via HelloWorldController et hello.blade.php sous Tailwind CSS v4.
description: >
  Prise en main de Composer, Artisan, de l'isolation PHP 8.5 et de la chaîne Route -> Contrôleur -> Vue Blade, puis installation du socle applicatif du Blog des Lauréats dans src/ avec validation de la communication PHP/Laravel/MySQL.
notions:
  - "Architecture MVC et cycle de vie d'une requête HTTP (index.php -> Kernel -> Routeur -> Contrôleur -> Vue Blade)"
  - "Migrations de base de données et schéma relationnel (configuration MySQL .env et .env.testing)"
  - "Routage déclaratif et routes nommées paramétrées (GET /hello dans routes/web.php)"
livrable: >
  Socle Laravel 13 dans src/ (HelloWorldController.php, routes/web.php, hello.blade.php, .env.testing) et fiche stack-technique.md.
travail_a_faire: >
  Configurer les bases MySQL blog_laureats (.env) et blog_laureats_test (.env.testing), exécuter les migrations initiales et livrer la route /hello via HelloWorldController et hello.blade.php.
---
