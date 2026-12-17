---
layout: tuto
title: "Prototyper les maquettes HTML interactives du Sprint 2"
sous_titre: "Créer sprint-2-accueil.html et admin/categories.html en HTML, Tailwind CSS et Preline UI"
slug: "prototyper-maquettes-html-sprint-2"
slug_domaine: "design"
slug_ua: "tests-utilisabilite-ergonomie"
permalink: /tutos/prototyper-maquettes-html-sprint-2/
tuto_id: "T.311.132"
version: "normal"
ua: "UA.311.13"
type: "tuto-sequence"
etape: 2021
nav_order: 2
branche: "sprint2"
livrable_sprint: "docs/conception/maquettes-iteration-2/sprint-2-accueil.html"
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
Vous venez de spécifier les 2 écrans du Sprint 2.

Vous allez maintenant construire leurs **maquettes HTML interactives** dans un dossier dédié à cette itération (`docs/conception/maquettes-iteration-2/`), sans modifier la maquette du Sprint 0. Ces prototypes s'ouvrent directement dans un navigateur web pour simuler le carrousel, les filtres et l'administration des catégories avant tout codage Laravel.

## 2. Fichiers de départ
- `docs/conception/maquettes-sprint-2.md` *(User Flow et spécification des 2 écrans S2)*.
- `docs/conception/maquettes-iteration-1/index.html` *(structure HTML/Tailwind de la maquette S1)*.
- `docs/conception/ui-kit-iteration-1.md` *(palette de couleurs et style des badges)*.

## 3. Notions Essentielles

### 3.1 Prototype HTML autonome vs application Laravel
Un **prototype HTML** sert à tester les écrans rapidement dans le navigateur avec de fausses données en mémoire (JavaScript), sans base de données ni serveur PHP.
On peut ainsi montrer l'interface aux utilisateurs dès le début du sprint et corriger les défauts visuels avant de coder.

### 3.2 Maquettes organisées par itération
Comme pour les diagrammes UML, on range les maquettes HTML de chaque évolution dans un dossier numéroté par itération. Cela permet de garder intactes les maquettes des itérations précédentes et de comparer facilement l'évolution du design.

### 3.3 Composants interactifs sur un Blog simplifié
Pour simuler un filtrage sans back-end sur un Blog, il suffit d'un tableau de faux articles et d'une variable qui mémorise le filtre choisi (exemple simplifié) :

```html
<div x-data="{ filtre: 'all' }">
  <button @click="filtre = 'all'">Tous</button>
  <button @click="filtre = 'laravel'">Laravel</button>
  <p x-show="filtre === 'devops'">Aucun article dans cette catégorie.</p>
</div>
```

- `x-data` déclare l'état local de la page (*exemple simplifié* : la variable `filtre`).
- `@click` change la valeur de l'état quand l'utilisateur clique sur un bouton.
- `x-show` affiche ou masque un bloc (comme l'état vide) selon la condition.

## 4. Pratique & Réalisation Guidée

1. **Étape 1 — Créer la maquette d'accueil (`docs/conception/maquettes-iteration-2/sprint-2-accueil.html`) :** Créez le dossier `docs/conception/maquettes-iteration-2/admin`, puis créez `docs/conception/maquettes-iteration-2/sprint-2-accueil.html` avec Tailwind CSS et Alpine.js (CDN) :
   - **En-tête :** logo `BL`, titre *Blog des Lauréats*, lien *Accueil* et lien relatif vers `admin/categories.html`.
   - **Carrousel des `3` derniers articles :** boutons *Précédent* et *Suivant* utilisables sur mobile (`375px`) sans masquer le titre.
   - **Barre de filtres :** bouton *Tous* + catégories (*Laravel*, *Entretiens*, *Architecture*, *Carrière*, *DevOps* à `0` article) avec style actif surligné (`bg-indigo-600 text-white`).
2. **Étape 2 — Ajouter la grille filtrée et l'état vide dans `sprint-2-accueil.html` :**
   - Affichez la grille des articles filtrés selon `activeCategory`.
   - Quand `filteredArticles.length === 0` (exemple : clic sur *DevOps*), affichez le panneau d'**état vide** avec un bouton *Voir tous les articles* qui réinitialise `activeCategory = 'all'`.
3. **Étape 3 — Créer la maquette d'administration (`docs/conception/maquettes-iteration-2/admin/categories.html`) :**
   - Ajoutez un lien retour vers `../sprint-2-accueil.html`.
   - Affichez la liste des catégories avec leur nom, slug, badge de couleur UI Kit, **compteur d'articles associés** et actions (*Modifier*, *Supprimer*).
   - Ajoutez le formulaire (*Nom*, *Couleur*, *Description*) avec validation et bandeau de succès/erreur.
   - Simulez le blocage de suppression : si le compteur est supérieur à `0`, affichez une alerte rouge claire (*« Suppression impossible : cette catégorie contient encore X article(s). »*).
4. **Étape 4 — Vérifier immédiatement dans le navigateur :** Ouvrez `docs/conception/maquettes-iteration-2/sprint-2-accueil.html` puis `admin/categories.html` dans Chrome/Edge. Testez les filtres (*Architecture*, *DevOps*, puis *Voir tous les articles*), testez le CRUD et l'alerte de suppression, puis passez en vue mobile (`375px` dans les DevTools `F12`) pour vérifier l'absence de débordement horizontal.

## 5. Livrable attendu
- **Livrables produits :**
  - `docs/conception/maquettes-iteration-2/sprint-2-accueil.html`
  - `docs/conception/maquettes-iteration-2/admin/categories.html`
- **Résultat de référence du formateur :** [maquettes-iteration-2 sur GitHub]({{ site.depot_imitation_url }}/tree/main/sprint-02/docs/conception/maquettes-iteration-2).

## 6. Glossaire
- **Prototype interactif HTML :** Maquette cliquable écrite en HTML/CSS/JS léger, sans serveur ni base de données.
- **Preline UI :** Bibliothèque de composants d'interface (carrousel, badges, alertes) construite sur Tailwind CSS.
- **UI Kit :** Document de référence regroupant couleurs, typographies et composants réutilisables d'un projet.
