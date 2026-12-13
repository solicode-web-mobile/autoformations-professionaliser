---
layout: tuto
title: "Comprendre le User Flow"
sous_titre: "Dessiner les étapes et les choix de navigation d'un utilisateur"
slug: "user-flow"
slug_domaine: "design"
slug_ua: "UA.311.12"
permalink: /tutos/user-flow/
tuto_id: "T.311.121"
version: "normal"
ua: "UA.311.12"
type: "tuto-atelier"
etape: 60
nav_order: 1
branche: "sprint0"
---

## 1. Contexte & Enjeux
Avant de dessiner les écrans d'un site, il faut définir le chemin suivi par l'utilisateur : par où il arrive, ce qu'il clique et ce qu'il obtient.

Le **User Flow** représente ce parcours étape par étape. Avec **Mermaid**, vous écrivez ce diagramme en texte simple directement dans un fichier Markdown versionné avec Git.

## 2. Ce que vous devez apprendre
- Décrire les étapes d'un parcours : point d'entrée, action, choix (décision) et résultat final.
- Utiliser la syntaxe de base de **Mermaid** (`flowchart TD`) :
  - `[Action]` : rectangle pour une étape ou un écran.
  - `{Choix ?}` : losange pour une décision ou une condition.
  - `-->|Oui|` : flèche orientée avec une étiquette.
- Prévoir les cas particuliers (par exemple : aucun résultat trouvé).

## 3. Travail à faire
Dessinez le parcours principal de votre **Projet Technique individuel** avec Mermaid :

1. **Étape 1 — Définir le scénario principal :** Décrivez comment un visiteur arrive sur votre page d'accueil, cherche un contenu et consulte un détail.
2. **Étape 2 — Ajouter les choix et cas vides :** Prévoyez au moins un losange de décision (ex. contenu trouvé ou aucun résultat).
3. **Étape 3 — Écrire le diagramme Mermaid :** Rédigez un bloc `mermaid` (`flowchart TD`) clair et lisible.
4. **Étape 4 — Enregistrer votre fiche :** Déposez votre travail dans `tutoriels/design/parcours-utilisateur-prototypage/user-flow/decouvrir-user-flow.md`.

## 4. Livrables attendus & Critères de validation
- **Livrable apprenant :** `tutoriels/design/parcours-utilisateur-prototypage/user-flow/decouvrir-user-flow.md`
- **Critères de validation :**
  - Le diagramme Mermaid est valide et s'affiche sans erreur.
  - Il montre clairement les actions de l'utilisateur et au moins un choix (`{...}`).
  - La fiche est enregistrée sur la branche `sprint0`.

## 5. Glossaire
- **User Flow :** Schéma qui montre le chemin suivi par un utilisateur dans une application.
- **Mermaid :** Langage texte simple qui permet de dessiner des diagrammes dans un fichier Markdown.
- **État vide (Empty State) :** Écran affiché quand une recherche ou un filtre ne donne aucun résultat.
