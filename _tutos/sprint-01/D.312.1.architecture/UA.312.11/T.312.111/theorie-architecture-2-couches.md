---
layout: tuto
title: "Découvrir l'architecture en 2 parties et l'ADR"
sous_titre: "Comprendre pourquoi séparer la couche de présentation de la couche métier et comment écrire un ADR simple"
slug: "separation-responsabilites"
slug_domaine: "architecture"
slug_ua: "architecture-deux-couches-adr"
permalink: /tutos/separation-responsabilites/
tuto_id: "T.312.111"
version: "normal"
ua: "UA.312.11"
type: "tuto-atelier"
etape: 1020
nav_order: 1
branche: "sprint1"
---

## 1. Contexte & Enjeux
Dans une application Web, si l'on regroupe au même endroit la réception des demandes utilisateur, les règles métier et l'accès aux données, le système devient vite difficile à lire, à faire évoluer et à tester.

Pour garder une organisation claire, on sépare l'application en **2 couches principales** :
- **Couche Contrôleur (Présentation) :** reçoit la demande de l'utilisateur et renvoie la réponse ou la vue.
- **Couche Service (Métier) :** traite les règles métier et communique avec la base de données.

Cet atelier vous apprend cette séparation des responsabilités et comment documenter un choix d'architecture dans un **ADR** (*Architecture Decision Record*).

## 2. Ce que vous devez apprendre
- Comprendre la différence entre une architecture tout-en-un et une architecture en 2 couches (Contrôleur léger ➔ Service métier).
- Connaître les 3 parties simples d'un **ADR** : le contexte (le problème), la décision (le choix) et les conséquences (avantages / limites).
- Dessiner un schéma simple en **Mermaid** montrant le trajet d'une demande entre les couches de l'application.

## 3. Travail à faire
Ancrez vos exemples et votre exemple d'ADR sur votre **Projet Technique individuel** *(cet atelier ne contient pas de solution formateur)*.

1. **Étape 1 — Comparer les deux architectures :** Expliquez avec vos mots pourquoi séparer la couche Contrôleur et la couche Service rend l'application plus claire, plus évolutive et plus facile à tester.
2. **Étape 2 — Écrire un exemple d'ADR simple :** Rédigez un ADR court avec 3 sections : *Contexte*, *Décision* et *Conséquences*.
3. **Étape 3 — Tracer le schéma des échanges :** Écrivez un `sequenceDiagram` Mermaid simple montrant le flux entre les couches : Utilisateur ➔ Contrôleur ➔ Service métier ➔ Base de données ➔ Vue.

## 4. Livrables attendus & Critères de validation
- **Livrable apprenant :** `tutoriels/architecture/architecture-deux-couches-adr/separation-responsabilites/decouvrir-separation-responsabilites.md`
- **Critères de validation :**
  - La séparation Contrôleur léger ➔ Service métier ➔ Base de données est expliquée sans entrer dans les détails d'un framework.
  - Un ADR court (Contexte, Décision, Conséquences) et un schéma Mermaid valide sont présents.
  - Les exemples sont ancrés sur votre Projet Technique individuel.

## 5. Glossaire
- **ADR :** Fiche courte qui garde la trace d'un choix d'architecture (problème, choix, conséquences).
- **Service métier :** Couche chargée de la logique métier et de la préparation des données entre le Contrôleur et la base de données.
