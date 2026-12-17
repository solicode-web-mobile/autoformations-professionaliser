---
title: "Base de données MySQL : Table categories, Clé Étrangère et Relations Eloquent (1:N)"
layout: ua
code: "UA.321.14"
slug: "migrations-relations-eloquent-categories"
type: "ua-tuto"
ordre: 5
competence: "C.321"
domaine: "D.321.1"
objectif: >
  Créer la table MySQL categories, relier articles via category_id (restrictOnDelete), configurer les modèles Eloquent Category/Article (hasMany/belongsTo) et peupler les données avec Factories et Seeders.
description: >
  Créer la table MySQL categories, relier articles via category_id (restrictOnDelete), configurer les modèles Eloquent Category/Article (hasMany/belongsTo) et peupler les données avec Factories et Seeders.
notions:
  - "Migrations de base de données et schéma relationnel : Créer une table parent et ajouter une clé étrangère foreignId()->constrained()->restrictOnDelete()."
  - "ORM Eloquent et modélisation des entités : Déclarer les relations 1:N (hasMany / belongsTo), ALLOWED_COLORS et générer des données liées."
---
