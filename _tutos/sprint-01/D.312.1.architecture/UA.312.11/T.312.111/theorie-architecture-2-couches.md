---
layout: tuto
title: "Architecture 2 couches (MVC + Service) et ADR"
sous_titre: "Comprendre la séparation des responsabilités, l'injection IoC et la rédaction d'un ADR"
slug: "separation-responsabilites"
slug_domaine: "architecture"
slug_ua: "architecture-deux-couches-adr"
permalink: /tutos/separation-responsabilites/
tuto_id: "T.312.111"
version: "normal"
ua: "UA.312.11"
type: "tuto-atelier"
etape: 1003
nav_order: 1
branche: "sprint1"
---

## 1. Contexte & Enjeux
Mettre des requêtes SQL ou Eloquent directement dans un contrôleur rend le code difficile à tester et à maintenir. Pour garder une application claire, on sépare la gestion HTTP (**Contrôleur mince**) de la logique métier (**Classe Service** ➔ **Modèle Eloquent**).

Cet atelier vous apprend à concevoir cette architecture en 2 couches et à écrire vos choix techniques dans un **ADR** (*Architecture Decision Record*).

## 2. Ce que vous devez apprendre
- Comparer un contrôleur obèse (*Fat Controller*) et un contrôleur mince qui appelle un Service.
- Comprendre l'inversion de contrôle (IoC) et l'injection de dépendances dans Laravel.
- Structurer un **ADR** (Contexte, Décision, Conséquences, Alternatives).
- Modéliser une table (`erDiagram`) et un flux HTTP (statut 200 et erreur 404) avec `sequenceDiagram` en **Mermaid**.

## 3. Travail à faire
Ancrez vos illustrations et votre exemple d'ADR sur votre **Projet Technique individuel** (la solution de référence du formateur dans `solution-ua-lab/` illustre le cas modèle **TodoList**, sans format Slide).

1. **Étape 1 — Comparer les deux approches :** Expliquez pourquoi déléguer les requêtes Eloquent à un Service facilite les tests.
2. **Étape 2 — Rédiger un exemple d'ADR :** Structurez un ADR court avec les 4 sections (Contexte, Décision, Conséquences, Alternatives).
3. **Étape 3 — Tracer le diagramme de séquence :** Écrivez un `sequenceDiagram` Mermaid montrant le trajet Route ➔ Contrôleur ➔ Service ➔ Modèle (cas 200 et 404).

## 4. Pistes de recherche active
- Pourquoi faut-il éviter d'écrire des requêtes Eloquent directement dans un contrôleur ?
- Comment Laravel crée-t-il automatiquement une classe Service passée dans le constructeur d'un contrôleur ?
- Quelles sont les 4 sections clés d'un ADR ?
- Comment représenter une branche alternative (`alt` 200 vs 404) dans un `sequenceDiagram` Mermaid ?

## 5. Livrables attendus & Critères de validation
- **Livrable apprenant :** `tutoriels/architecture/architecture-deux-couches-adr/separation-responsabilites/decouvrir-separation-responsabilites.md`
- **Critères de validation :**
  - La séparation Contrôleur mince ➔ Service ➔ Modèle Eloquent est clairement expliquée.
  - La structure d'un ADR et un `sequenceDiagram` Mermaid valide sont présentés.
  - Les exemples sont ancrés sur votre Projet Technique individuel.

## 6. Glossaire
- **ADR :** Document court qui garde la trace d'une décision d'architecture technique.
- **IoC :** Mécanisme de Laravel qui injecte automatiquement les dépendances dans le constructeur d'une classe.
