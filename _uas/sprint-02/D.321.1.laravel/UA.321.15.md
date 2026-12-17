---
title: "Couches Applicatives : Services, FormRequest, CRUD Catégories et Vues Preline UI"
layout: ua
code: "UA.321.15"
slug: "crud-categories-filtrage-preline"
type: "ua-tuto"
ordre: 5
competence: "C.321"
domaine: "D.321.1"
objectif: >
  Développer CategoryService, étendre ArticleService (carrousel + filtrage par slug), sécuriser les formulaires avec FormRequest, implémenter Admin\CategoryController et mettre à jour les vues Preline UI.
description: >
  Développer CategoryService, étendre ArticleService (carrousel + filtrage par slug), sécuriser les formulaires avec FormRequest, implémenter Admin\CategoryController et mettre à jour les vues Preline UI.
notions:
  - "ORM Eloquent et modélisation des entités : Expliquer et utiliser with(), withCount(), when(), whereHas(), limit() et withQueryString()."
  - "Form Requests et validation sécurisée des entrées : Encapsuler les règles de validation StoreCategoryRequest et UpdateCategoryRequest (Rule::unique, Rule::in)."
  - "Contrôleurs HTTP et scaffolding Artisan : Créer Admin\\CategoryController en contrôleur mince CRUD et gérer DomainException lors de destroy()."
  - "Routage déclaratif et routes nommées paramétrées : Déclarer Route::prefix('admin')->name('admin.')->group(...) avec Route::resource('categories')->except(['show'])."
  - "Gabarits Blade et directives de présentation : Intégrer le carrousel Preline UI, la barre de filtres actifs, l'état vide et les vues CRUD admin."
---
