---
layout: tuto
title: "Modéliser le User Flow et spécifier les écrans du Sprint 2"
sous_titre: "Décrire les parcours utilisateur et les écrans du Sprint 2 (carrousel, filtres, CRUD)"
slug: "user-flow-specifications-maquette-s2"
slug_domaine: "design"
slug_ua: "tests-utilisabilite-ergonomie"
permalink: /tutos/user-flow-specifications-maquette-s2/
tuto_id: "T.311.131"
version: "normal"
ua: "UA.311.13"
type: "tuto-sequence"
etape: 2020
nav_order: 1
branche: "sprint2"
livrable_sprint: "docs/conception/maquettes-sprint-2.md"
data_code_depart: ""
data_code_solution: ""
---

<script>
  window.pageData = {
    code_depart: {{ page.data_code_depart | jsonify }},
    code_solution: {{ page.data_code_solution | jsonify }}
  };
</script>

## 1. Contexte & Objectif
Vous démarrez le **Sprint 2** du **Blog des Lauréats**.

Selon le cycle du projet, chaque sprint (à partir du Sprint 2) commence par une itération **Design Thinking** avant de modéliser en UML et de coder. Vous allez donc tracer le **User Flow** du filtrage par catégorie et écrire la spécification des **2 écrans du Sprint 2** (accueil avec carrousel/filtres et page d'administration des catégories).

## 2. Fichiers de départ
- `scrum/backlog-refinement-s2.md` *(critères d'acceptation de `US-02`, `US-03A` et `US-03B`)*.
- `docs/conception/ui-kit-iteration-1.md` *(palette Tailwind, badges de catégories et règles d'espacement du Blog)*.
- `docs/analyse/personas-iteration-1.md` *(profils de *Youssef* lecteur et *Karim* administrateur)*.

## 3. Notions Essentielles

### 3.1 Itération Design Thinking au début du sprint vs Sprint Review
Au début du Sprint 2, on dessine et on vérifie les **maquettes** avant d'écrire une seule ligne de code Laravel.
À la fin du sprint, pendant la **Sprint Review**, on teste au contraire la **vraie application** déjà développée.

### 3.2 User Flow avec branche conditionnelle
Un **User Flow** décrit étape par étape le chemin de l'utilisateur dans l'interface.
Quand une action peut donner deux résultats différents (par exemple : des articles trouvés ou aucun article), on utilise un losange de choix (`{...}`) pour montrer les **2 branches**, dont l'**état vide** (*Empty State*).

**Exemple simplifié (Blog — filtrage d'articles) :**

```mermaid
flowchart TD
    A["Lecteur sur l'accueil du Blog"] --> B["Clique sur un thème"]
    B --> C{"Y a-t-il des articles ?"}
    C -- "Oui" --> D["Affiche la liste filtrée"]
    C -- "Non" --> E["Affiche un message vide + bouton Retour"]
```

### 3.3 Spécification UX d'un écran responsive
Une spécification UX décrit **ce que l'écran contient** et **comment il réagit**, sans écrire de code PHP :
- **Zones principales :** en-tête, zone de mise en avant, barre d'actions, grille ou liste.
- **États interactifs :** élément actif (badge sélectionné), message d'état vide, message de succès ou d'erreur.
- **Comportement mobile (`375px`) et ordinateur :** pas de texte coupé ni de boutons qui se chevauchent.

## 4. Pratique & Réalisation Guidée

1. **Étape 1 — Préparer le document `docs/conception/maquettes-sprint-2.md` :** Créez le fichier `docs/conception/maquettes-sprint-2.md` avec une référence relative vers `./ui-kit-iteration-1.md`.
2. **Étape 2 — Tracer le User Flow du filtrage par catégorie :** Ajoutez la section `## 1. User Flow : Filtrage par Catégorie sur l'Accueil` avec un diagramme `flowchart TD` qui relie :
   - L'arrivée du visiteur sur `/`.
   - La consultation du carrousel des `3` derniers articles.
   - Le clic sur un badge de catégorie.
   - La branche `Articles trouvés ?` : **Oui** (grille filtrée + badge actif surligné) ou **Non** (État Vide + lien *Voir tous les articles*).
   - Le clic vers la page détail `/articles/{id}`.
3. **Étape 3 — Spécifier les 2 écrans du Sprint 2 :** Ajoutez la section `## 2. Spécification des Écrans Sprint 2` :
   - **Écran 1 (`/`) :** lien futur `./maquettes-iteration-2/sprint-2-accueil.html`, carrousel Preline UI des 3 articles récents avec flèches adaptées au mobile (`375px`), barre de filtres (*Tous* + catégories), et grille 1/2/3 colonnes.
   - **Écran 2 (`/admin/categories`) :** lien futur `./maquettes-iteration-2/admin/categories.html`, liste des catégories avec nom, slug, couleur, compteur d'articles et actions (*Modifier*, *Supprimer*), formulaire (`name`, `color`, `description`), et bandeaux de succès/erreur (cas de suppression bloquée).
4. **Étape 4 — Vérifier immédiatement l'affichage :** Ouvrez l'aperçu Markdown dans VS Code (`Ctrl+Shift+V`) et vérifiez que le diagramme `flowchart TD` s'affiche sans erreur de syntaxe et que les deux branches (*Oui* / *Non*) sont bien lisibles.

## 5. Livrable attendu
- **Livrable produit :** `docs/conception/maquettes-sprint-2.md`.
- **Résultat de référence du formateur :** [maquettes-sprint-2.md]({{ site.depot_imitation_url }}/blob/main/sprint-02/docs/conception/maquettes-sprint-2.md).

## 6. Glossaire
- **Itération Design Thinking :** Cycle court en début de sprint pour concevoir et tester la maquette avant de coder.
- **User Flow :** Schéma simple des écrans et des choix suivis par un utilisateur pour accomplir une action.
- **État vide (Empty State) :** Écran clair affiché quand une liste ou un filtre ne renvoie aucun résultat, avec une action de sortie.
