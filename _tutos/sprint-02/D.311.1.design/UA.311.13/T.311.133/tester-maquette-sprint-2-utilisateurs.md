---
layout: tuto
title: "Tester la maquette du Sprint 2 avec les utilisateurs (Nielsen et grille Design Thinking)"
sous_titre: "Évaluer le prototype HTML S2 sur des scénarios réels et lister les ajustements avant codage"
slug: "tester-maquette-sprint-2-utilisateurs"
slug_domaine: "design"
slug_ua: "tests-utilisabilite-ergonomie"
permalink: /tutos/tester-maquette-sprint-2-utilisateurs/
tuto_id: "T.311.133"
version: "normal"
ua: "UA.311.13"
type: "tuto-sequence"
etape: 2022
nav_order: 3
branche: "sprint2"
livrable_sprint: "docs/design-thinking/test-prototype-sprint-2.md"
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
Vos deux maquettes HTML du Sprint 2 sont prêtes dans le navigateur.

Avant d'écrire la modélisation UML finale ou le code Laravel du Sprint 2, vous devez contrôler l'ergonomie de ces maquettes selon **les 10 heuristiques de Nielsen**, puis les faire tester par de vrais profils d'utilisateurs afin de repérer les points de friction dès maintenant.

## 2. Fichiers de départ
- `docs/conception/maquettes-iteration-2/sprint-2-accueil.html` *(maquette accueil S2 à évaluer)*.
- `docs/conception/maquettes-iteration-2/admin/categories.html` *(maquette admin S2 à évaluer)*.
- `docs/analyse/personas-iteration-1.md` *(personas *Youssef* lecteur et *Karim* administrateur)*.

## 3. Notions Essentielles

### 3.1 Les 10 heuristiques d'utilisabilité de Jakob Nielsen
Les **10 heuristiques de Nielsen** sont 10 règles simples pour repérer rapidement les défauts d'une interface sur un Blog :

1. **Visibilité de l'état du système :** l'utilisateur voit toujours où il est (exemple : le badge de la catégorie choisie reste surligné).
2. **Correspondance avec le monde réel :** les textes utilisent des mots simples et connus des lecteurs (*Article*, *Catégorie*, *Supprimer*), pas du jargon interne.
3. **Contrôle et liberté de l'utilisateur :** l'utilisateur peut sortir facilement d'une impasse (exemple : bouton *Voir tous les articles* sur un filtre vide).
4. **Cohérence et standards :** les mêmes couleurs et formes de boutons gardent le même sens sur toutes les pages.
5. **Prévention des erreurs :** l'interface empêche une action risquée avant l'erreur (exemple : blocage de suppression si une catégorie contient des articles).
6. **Reconnaissance plutôt que rappel :** les options restent visibles à l'écran (badges cliquables, compteur affiché), sans obliger à tout mémoriser.
7. **Flexibilité et efficacité d'utilisation :** les tâches fréquentes se font en 1 clic (filtrer depuis l'accueil, revenir à *Tous*).
8. **Design esthétique et minimaliste :** chaque carte montre seulement l'essentiel (titre, catégorie, auteur, temps de lecture), sans texte inutile.
9. **Aide à la reconnaissance et correction des erreurs :** en cas d'erreur, un message clair explique pourquoi et comment corriger (exemple : *« Le nom de la catégorie est obligatoire »*).
10. **Aide et documentation :** de courtes indications dans les champs ou boutons guident l'utilisateur quand il hésite.

### 3.2 Protocole de test de maquette (sans guider l'utilisateur)
Un **test de prototype** observe ce que fait l'utilisateur **sans l'aider** :
- On donne une **consigne neutre** (*« Cherche les articles sur DevOps »*), sans jamais dire *« Clique sur le bouton violet à droite »*.
- On note ce qu'il comprend, où il hésite et ce qu'il demande, sur écran d'ordinateur et sur mobile (`375px`).

### 3.3 Grille de synthèse Design Thinking (`+ / - / ? / !`)
Après les essais, on classe chaque retour en 4 listes claires :
- **`+` Ce qui a plu :** points réussis à conserver.
- **`-` Points de friction :** difficultés ou gênes observées.
- **`?` Questions posées :** doutes exprimés par les utilisateurs.
- **`!` Ajustements retenus :** améliorations concrètes à intégrer dans le Sprint 2.

## 4. Pratique & Réalisation Guidée

1. **Étape 1 — Inspecter les 2 maquettes avec les 10 heuristiques de Nielsen :** Ouvrez `docs/conception/maquettes-iteration-2/sprint-2-accueil.html` et `docs/conception/maquettes-iteration-2/admin/categories.html` sur ordinateur puis en mobile (`375px`). Passez en revue chacune des **10 heuristiques de Nielsen** (visibilité du filtre actif, bouton *Voir tous les articles*, clarté de l'alerte de suppression, compteur d'articles, taille des flèches du carrousel sur mobile).
2. **Étape 2 — Préparer 3 scénarios observables de test :**
   - **Scénario 1 (Carrousel) :** parcourir les 3 derniers articles sur l'accueil (`Youssef`).
   - **Scénario 2 (Filtrage & état vide) :** filtrer par une catégorie puis cliquer sur une catégorie vide (*DevOps*) et revenir à tous les articles (`Youssef`).
   - **Scénario 3 (CRUD Catégories) :** créer une catégorie puis tenter de supprimer une catégorie qui contient déjà des articles (`Karim`).
3. **Étape 3 — Conduire le test utilisateur sur les maquettes :** Faites exécuter les 3 scénarios à deux personnes représentant *Youssef* et *Karim* sans leur souffler où cliquer, et relevez leurs remarques en temps réel.
4. **Étape 4 — Rédiger `docs/design-thinking/test-prototype-sprint-2.md` :** Créez le dossier `docs/design-thinking/` puis rédigez `docs/design-thinking/test-prototype-sprint-2.md` avec :
   - Le cadre du test (liens relatifs `../conception/maquettes-iteration-2/...`, `../conception/maquettes-sprint-2.md`, `../conception/ui-kit-iteration-1.md`, et participants).
   - Les 3 scénarios testés.
   - La grille `+`, `-`, `?`, `!` (ex. garder les flèches du carrousel sans masquer le titre sur `375px`, afficher le compteur d'articles dans la liste admin, garder le badge actif surligné et afficher une alerte claire en cas de suppression liée).
   - Le verdict final (**Prototype validé avec ajustements**).
5. **Étape 5 — Vérifier immédiatement les liens et le contenu :** Relisez `docs/design-thinking/test-prototype-sprint-2.md` dans l'aperçu Markdown de VS Code (`Ctrl+Shift+V`) et vérifiez que tous les liens relatifs vers `../conception/...` s'ouvrent bien.

## 5. Livrable attendu
- **Livrable produit :** `docs/design-thinking/test-prototype-sprint-2.md`.
- **Résultat de référence du formateur :** [test-prototype-sprint-2.md]({{ site.depot_imitation_url }}/blob/main/sprint-02/docs/design-thinking/test-prototype-sprint-2.md).

## 6. Glossaire
- **10 heuristiques de Nielsen :** Dix règles ergonomiques de référence pour évaluer la qualité d'une interface utilisateur.
- **Test de prototype :** Observation d'utilisateurs réels sur une maquette HTML avant le développement applicatif.
- **Grille `+ / - / ? / !` :** Outil visuel Design Thinking pour classer points forts, blocages, questions et améliorations.
