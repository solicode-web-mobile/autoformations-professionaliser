---
layout: tuto
title: "Choisir l'architecture MVC + Couche Service et rédiger l'ADR-01"
sous_titre: "Ajouter la couche Service à MVC et noter ce choix dans docs/architecture/adr-01-consultation-article.md"
slug: "pratique-decision-architecture-adr"
slug_domaine: "architecture"
slug_ua: "architecture-deux-couches-adr"
permalink: /tutos/pratique-decision-architecture-adr/
tuto_id: "T.312.112"
version: "normal"
ua: "UA.312.11"
type: "tuto-sequence"
etape: 1021
nav_order: 2
branche: "sprint1"
livrable_sprint: "docs/architecture/adr-01-consultation-article.md"
---

## 1. Contexte & Objectif
Dans `T.312.111`, vous avez vu l'architecture **MVC** et la limite d'un Contrôleur qui contient toute la logique métier.

Vous allez maintenant découvrir notre architecture **MVC + Couche Service**, puis écrire le choix de cette organisation dans le fichier `docs/architecture/adr-01-consultation-article.md` *(le modèle de données est traité séparément en UML dans `UA.311.21`)*.

## 3. Notions Essentielles

### 3.1 De MVC à « MVC + Couche Service »
On parle parfois d'« architecture en 2 couches » pour opposer le Contrôleur et le Service. Ce nom est incomplet car il cache le **Modèle** et la **Vue**.
En réalité, nous utilisons **MVC + Couche Service** :
- Nous gardons les 3 rôles **MVC** (*Modèle*, *Vue*, *Contrôleur*).
- Nous ajoutons une **couche Service** entre le **Contrôleur** et le **Modèle** pour y placer toutes les règles métier.
- Le Contrôleur reste alors un **Contrôleur mince** (*thin controller*) : il reçoit la demande, appelle le Service et renvoie la Vue.

```mermaid
flowchart LR
    USER["Utilisateur / Navigateur"] --> CTRL["Contrôleur (Présentation)"]
    CTRL --> SVC["Couche Service (Logique métier)"]
    SVC --> MODEL["Modèle (Accès aux données)"]
    MODEL --> DB[("Base de Données")]
    CTRL --> VIEW["Vue (Affichage HTML)"]
```

### 3.2 C'est quoi un ADR (*Architecture Decision Record*) ?
Un **ADR** est une fiche courte qui explique une décision d'architecture importante en 3 parties :
1. **Contexte :** quel problème devons-nous résoudre ?
2. **Décision :** quelle organisation choisissons-nous (avec un schéma simple) ?
3. **Conséquences :** quels sont les avantages et les limites de ce choix ?

Un seul fichier ADR suffit au départ : il garde à la fois le schéma d'architecture et les raisons du choix, sans copier les mêmes explications dans deux documents différents.

## 4. Pratique & Réalisation Guidée

1. **Étape 1 — Créer `docs/architecture/adr-01-consultation-article.md` :**
   Créez le fichier avec les 3 sections **Contexte**, **Décision** et **Conséquences** (voir la référence [adr-01-consultation-article.md]({{ site.depot_imitation_url }}/blob/main/sprint-01/docs/architecture/adr-01-consultation-article.md)) :
   - **Contexte :** en Sprint 1 (`US-01`), mettre les requêtes et les calculs dans le Contrôleur le rend trop lourd.
   - **Décision :** adopter **MVC + Couche Service**, ajouter le schéma `flowchart LR` (Utilisateur ➔ Contrôleur ➔ Couche Service ➔ Modèle ➔ Base de données, et Contrôleur ➔ Vue) et décrire la responsabilité de chaque couche.
   - **Conséquences :** avantages (responsabilités claires, code facile à tester) et limites (un fichier Service en plus pour les cas simples).
2. **Étape 2 — Vérifier le document :**
   - Prévisualisez le diagramme Mermaid dans VS Code pour vérifier qu'il s'affiche sans erreur.
   - Vérifiez que l'ADR reste au niveau **architecture** : aucun code PHP/Laravel et aucun diagramme de tables de base de données n'y apparaît *(le modèle de données est traité en UML dans `UA.311.21`)*.

## 5. Livrable attendu
- **Fichier créé :** `docs/architecture/adr-01-consultation-article.md`
- **Résultat de référence :** [adr-01-consultation-article.md]({{ site.depot_imitation_url }}/blob/main/sprint-01/docs/architecture/adr-01-consultation-article.md)

## 6. Glossaire
- **Architecture MVC + Couche Service :** organisation MVC enrichie d'une couche Service qui porte la logique métier.
- **Contrôleur mince :** contrôleur qui délègue la logique métier à un Service et ne fait que recevoir la requête et renvoyer la vue.
- **Couche Service :** couche placée entre le Contrôleur et le Modèle pour regrouper les règles métier.
- **ADR (*Architecture Decision Record*) :** fiche courte qui garde la trace d'un choix d'architecture (Contexte, Décision, Conséquences).
