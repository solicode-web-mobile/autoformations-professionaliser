---
title: "Couches Applicatives : Services, Contrôleurs Minces, Blade & Erreur 404"
layout: ua
code: "UA.321.13"
slug: "services-controleurs-vues-blade"
maturite: "ua-lab-non_guidee"
ordre: 4
competence: "C.321"
domaine: "D.321.1"
objectif: >
  Implémenter le service métier ArticleService, développer les contrôleurs minces HomeController et ArticleController avec injection de dépendances IoC, déclarer les routes publiques nommées, structurer le layout maître Blade sous Tailwind v4 / Preline UI et gérer proprement l'erreur HTTP 404.
description: >
  Mise en œuvre d'un service métier injecté dans un contrôleur mince et héritage de vues Blade, puis réalisation complète de la page d'accueil dynamique et de la page de détail d'un article du Blog des Lauréats.
notions:
  - "Contrôleurs HTTP et scaffolding Artisan (HomeController, ArticleController)"
  - "Gabarits Blade et directives de présentation (@foreach, @forelse, interpolation sécurisée)"
  - "Héritage de gabarit maître et composants d'interface (layouts/app.blade.php, @extends, @yield, @section)"
  - "Injection de dépendances et conteneur IoC (résolution d'ArticleService)"
livrable: >
  ArticleService.php, HomeController.php, ArticleController.php, routes/web.php, layouts/app.blade.php, home.blade.php, articles/show.blade.php et errors/404.blade.php.
travail_a_faire: >
  Créer ArticleService, injecter le service dans HomeController et ArticleController, déclarer les routes nommées, construire le layout maître et les vues Blade sous Tailwind CSS / Preline UI avec page 404 personnalisée.
---
