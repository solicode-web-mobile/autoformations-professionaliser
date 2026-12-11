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
maturite: "lab"
type: "tuto-atelier"
etape: 1003
nav_order: 1
simplified: true
en_construction: false
branche: "sprint1"
statut_realisation: "a_realiser"
---

## 1. Contexte & Enjeux
Mettre des requêtes SQL ou Eloquent directement dans un contrôleur rend le code difficile à tester et à maintenir. Pour garder une application claire, on sépare l'orchestration HTTP (**Contrôleur mince**) de la logique métier et d'accès aux données (**Classe Service** ➔ **Modèle Eloquent**).

Cet atelier vous apprend à concevoir cette architecture en 2 couches et à documenter vos choix techniques dans un **ADR** (*Architecture Decision Record*).

## 2. Ce que vous devez apprendre
- Comparer un contrôleur obèse (*Fat Controller*) et un contrôleur mince déléguant à un Service.
- Comprendre l'inversion de contrôle (IoC) et l'injection de dépendances dans Laravel.
- Structurer un **ADR** (Contexte, Décision, Conséquences, Alternatives).
- Modéliser un schéma relationnel (`erDiagram`) et un flux HTTP (statut 200 et erreur 404) avec `sequenceDiagram` en **Mermaid**.

## 3. Travail à faire
Effectuez les recherches nécessaires et réalisez une fiche de synthèse ainsi qu'un diaporama **Marp** expliquant le découpage en 2 couches (Contrôleur ➔ Service ➔ Eloquent), l'injection IoC et la structure d'un ADR.

Ancrez vos illustrations et votre exemple d'ADR sur le sujet de votre **Projet Technique individuel**.

## 4. Pistes de recherche active
- Pourquoi faut-il éviter d'écrire des requêtes Eloquent directement dans un contrôleur ?
- Comment Laravel résout-il automatiquement une classe Service passée dans le constructeur d'un contrôleur ?
- Quelles sont les 4 sections clés d'un ADR ?
- Comment représenter une branche alternative (`alt` 200 vs 404) dans un `sequenceDiagram` Mermaid ?

## 5. Livrables attendus & Critères de validation
- **Livrables attendus (sur votre dépôt, sous `tutoriels/architecture/architecture-deux-couches-adr/separation-responsabilites/`) :**
  - Fiche de synthèse Markdown (`separation-responsabilites.md`).
  - Diaporama Marp (`presentation-separation-responsabilites.md`).
- **Critères de validation :**
  - [ ] La séparation Contrôleur mince ➔ Service ➔ Modèle Eloquent est clairement expliquée.
  - [ ] La structure d'un ADR et un `sequenceDiagram` Mermaid valide sont présentés.
  - [ ] Les exemples sont ancrés sur votre Projet Technique individuel.
