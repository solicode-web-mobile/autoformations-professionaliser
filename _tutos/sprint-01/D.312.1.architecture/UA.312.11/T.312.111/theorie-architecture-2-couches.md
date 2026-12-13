---
layout: tuto
title: "Découvrir l'architecture en 2 parties et l'ADR"
sous_titre: "Comprendre pourquoi séparer le Contrôleur du Service et comment écrire un ADR simple"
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
Au Sprint 0, vous avez créé un contrôleur simple pour afficher une page. Quand l'application lit des données dans la base de données, mettre tout le code dans le contrôleur le rend vite long et difficile à tester.

Pour garder un code clair, on sépare le travail en **2 parties** :
- Le **Contrôleur léger** reçoit la demande du navigateur et renvoie la page.
- Une classe **Service** s'occupe de chercher et préparer les données.

Cet atelier vous apprend cette organisation simple et comment noter un choix technique dans un **ADR** (*Architecture Decision Record*).

## 2. Ce que vous devez apprendre
- Comprendre la différence entre un contrôleur trop chargé et un contrôleur léger qui appelle un Service.
- Connaître les 3 parties simples d'un **ADR** : le contexte (le problème), la décision (le choix) et les conséquences (avantages / limites).
- Dessiner un schéma simple en **Mermaid** montrant le trajet d'une demande (page trouvée `200` ou page absente `404`).

## 3. Travail à faire
Ancrez vos exemples et votre exemple d'ADR sur votre **Projet Technique individuel** *(cet atelier ne contient pas de solution formateur)*.

1. **Étape 1 — Comparer les deux façons de coder :** Expliquez avec vos mots pourquoi séparer le Contrôleur et le Service rend le code plus facile à lire et à tester.
2. **Étape 2 — Écrire un exemple d'ADR simple :** Rédigez un ADR court avec 3 sections : *Contexte*, *Décision* et *Conséquences*.
3. **Étape 3 — Tracer le schéma des échanges :** Écrivez un `sequenceDiagram` Mermaid simple montrant : Navigateur ➔ Route ➔ Contrôleur ➔ Service ➔ Base de données (cas `200` et cas `404`).

## 4. Livrables attendus & Critères de validation
- **Livrable apprenant :** `tutoriels/architecture/architecture-deux-couches-adr/separation-responsabilites/decouvrir-separation-responsabilites.md`
- **Critères de validation :**
  - La séparation Contrôleur léger ➔ Service ➔ Base de données est expliquée simplement.
  - Un ADR court (Contexte, Décision, Conséquences) et un schéma Mermaid valide sont présents.
  - Les exemples sont ancrés sur votre Projet Technique individuel.

## 5. Glossaire
- **ADR :** Fiche courte qui garde la trace d'un choix d'architecture (problème, choix, conséquences).
- **Service :** Classe PHP qui regroupe la logique de recherche et de préparation des données.
