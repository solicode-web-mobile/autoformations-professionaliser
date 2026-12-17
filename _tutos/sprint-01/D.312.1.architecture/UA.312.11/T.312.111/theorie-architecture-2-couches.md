---
layout: tuto
title: "Comprendre les responsabilités et l'architecture MVC"
sous_titre: "Séparer Modèle, Vue et Contrôleur et repérer les limites d'un Contrôleur qui fait tout"
slug: "separation-responsabilites"
slug_domaine: "architecture"
slug_ua: "architecture-deux-couches-adr"
permalink: /tutos/separation-responsabilites/
tuto_id: "T.312.111"
version: "normal"
ua: "UA.312.11"
type: "tuto-sequence"
etape: 1020
nav_order: 1
branche: "sprint1"
---

## 1. Contexte & Objectif
Dans le Sprint 0, votre page `/hello` était très simple. Dans ce Sprint 1, le **Blog des Lauréats** affiche la liste des articles publiés et la page d'un article.

Avant d'écrire du code, vous devez savoir comment ranger les fichiers de votre application. Ce tutoriel vous apprend ce qu'est une **responsabilité**, puis comment fonctionne l'architecture **MVC** (*Modèle — Vue — Contrôleur*).

## 3. Notions Essentielles

### 3.1 C'est quoi une responsabilité ?
Une **responsabilité** est un rôle précis donné à une partie de votre programme.
- Afficher une page HTML est une responsabilité.
- Lire des articles dans la base de données est une autre responsabilité.
- Recevoir la demande du navigateur est une troisième responsabilité.

Si vous mettez toutes les responsabilités dans un seul bloc de code, le code devient long, difficile à lire et difficile à tester.

### 3.2 L'architecture MVC (*Modèle — Vue — Contrôleur*)
Pour éviter ce mélange, les frameworks Web modernes (comme Laravel) utilisent l'architecture **MVC**. Elle sépare l'application en **3 responsabilités** :
- **Modèle (`M`) :** gère les données et communique avec la base de données.
- **Vue (`V`) :** affiche les données en HTML à l'utilisateur.
- **Contrôleur (`C`) :** reçoit la demande du navigateur, demande les données au Modèle et renvoie la Vue.

```mermaid
flowchart LR
    USER["Utilisateur / Navigateur"] --> CTRL["Contrôleur (C)"]
    CTRL <--> MODEL["Modèle (M)"]
    MODEL <--> DB[("Base de Données")]
    CTRL --> VIEW["Vue (V)"]
```

### 3.3 La limite d'un Contrôleur qui grossit
Dans un petit projet, le **Contrôleur** parle directement au **Modèle**.
Mais quand le projet grandit, le Contrôleur reçoit trop de règles métier :
- filtrer uniquement les articles publiés,
- calculer le temps de lecture,
- vérifier si l'article existe ou renvoyer une erreur.

Le Contrôleur reprend alors trop de responsabilités. Dans le tutoriel suivant (`T.312.112`), nous allons résoudre ce problème en ajoutant une **couche Service** à **MVC**.

## 4. Pratique & Réalisation Guidée

1. **Étape 1 — Classer les responsabilités du Blog des Lauréats en MVC :**
   Sur le besoin `US-01` (afficher la page d'accueil et la page d'un article), identifiez le rôle de chaque partie :
   - Quelle partie affiche la carte HTML d'un article ? ➔ **Vue**.
   - Quelle partie lit la table des articles ? ➔ **Modèle**.
   - Quelle partie reçoit l'URL `/` ou `/articles/1` ? ➔ **Contrôleur**.
2. **Étape 2 — Repérer les règles métier à sortir du Contrôleur :**
   Listez les règles de `US-01` qui ne concernent ni l'affichage HTML, ni la simple lecture SQL :
   - ne montrer que les articles publiés,
   - calculer les minutes de lecture,
   - bloquer l'accès à un brouillon.

## 5. Livrable attendu
- **Validation des notions :** vous distinguez clairement les 3 rôles **MVC** et vous comprenez pourquoi il ne faut pas surcharger le Contrôleur avec les règles métier (suite directe dans `T.312.112`).

## 6. Glossaire
- **Responsabilité :** rôle précis attribué à une partie d'une application.
- **MVC :** architecture qui sépare une application Web en 3 rôles (*Modèle*, *Vue*, *Contrôleur*).
- **Modèle (`M`) :** partie chargée des données et des échanges avec la base de données.
- **Vue (`V`) :** partie chargée de l'affichage HTML pour l'utilisateur.
- **Contrôleur (`C`) :** partie qui reçoit la demande HTTP et coordonne la réponse.
