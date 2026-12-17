---
layout: tuto
title: "Faire évoluer les cas d'utilisation par Acteur et par Sprint (Itération 2)"
sous_titre: "Créer les diagrammes Visiteur, Admin et Sprint 2 dans docs/analyse/uml-cas-*-iteration-2.md"
slug: "uml-cas-utilisation-iteration-2"
slug_domaine: "uml"
slug_ua: "modelisation-uml-iteration-2"
permalink: /tutos/uml-cas-utilisation-iteration-2/
tuto_id: "T.311.221"
version: "normal"
ua: "UA.311.22"
type: "tuto-sequence"
etape: 2060
nav_order: 1
branche: "sprint2"
livrable_sprint: "docs/analyse/uml-cas-visiteur-iteration-2.md"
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
Après avoir validé les maquettes du Sprint 2, vous passez à la phase **Analyse** pour le **Blog des Lauréats**.

Vous allez faire évoluer les **cas d'utilisation** à l'**Itération 2** : compléter l'acteur *Visiteur*, ajouter la première vue pour l'*Administrateur* et regrouper les fonctionnalités du Sprint 2, sans recréer les diagrammes qui n'ont pas changé.

## 2. Fichiers de départ
- `docs/analyse/uml-contexte-iteration-1.md` *(à relire pour vérifier si les acteurs externes changent)*.
- `docs/analyse/uml-cas-visiteur-iteration-1.md` *(base des cas Visiteur du Sprint 1, à ne pas modifier)*.
- `docs/conception/maquettes-sprint-2.md` et `sprints/sprint-2.md` *(périmètre de `US-02`, `US-03A` et `US-03B`)*.

## 3. Notions Essentielles

### 3.1 Modélisation itérative (`numéro d'itération = numéro de Sprint`)
En conception itérative, chaque diagramme évolue seulement quand le sprint modifie son contenu :
- **Diagramme inchangé :** si aucun nouvel acteur externe n'apparaît au Sprint 2, on ne crée pas de fichier `iteration-2.md` pour le contexte. Il reste à l'**Itération 1**.
- **Diagramme modifié ou nouveau :** le suffixe suit toujours le numéro du sprint (`-iteration-2.md`), même pour un acteur qui apparaît pour la première fois au Sprint 2. On ne modifie jamais les fichiers `-iteration-1.md`.

### 3.2 Vue par Acteur vs Vue par Sprint (`usecase-beta`)
Pour garder la trace de l'évolution d'un Blog sans tout mélanger :
- **La vue par Acteur** montre toutes les actions d'un même utilisateur jusqu'à l'itération en cours (`extend` relie une action optionnelle à l'action de base).
- **La vue par Sprint** montre uniquement les nouveaux cas à développer dans le sprint courant (`UC2.*` pour le Sprint 2).

**Exemple simplifié (Blog — ajout d'un acteur Modérateur au Sprint 2) :**

```mermaid
usecase-beta
actor Moderateur("Modérateur")

systemBoundary "Cas d'utilisation : Modérateur (Exemple simplifié)"
    UC2_A("Classer les articles")
end

Moderateur -- UC2_A
```

## 4. Pratique & Réalisation Guidée

1. **Étape 1 — Vérifier le diagramme de contexte :** Ouvrez `docs/analyse/uml-contexte-iteration-1.md`. Les trois acteurs (*Visiteur*, *Lauréat*, *Modérateur / Admin*) sont déjà présents : **ne créez pas** de `uml-contexte-iteration-2.md`.
2. **Étape 2 — Créer `docs/analyse/uml-cas-visiteur-iteration-2.md` :** Conservez `uml-cas-visiteur-iteration-1.md` intact, puis créez `docs/analyse/uml-cas-visiteur-iteration-2.md` en ajoutant `UC2.1` (filtrer les articles par catégorie) qui étend `UC1.1` :

```mermaid
usecase-beta
actor Visiteur("Visiteur / Apprenant (Youssef)")

systemBoundary "Cas d'utilisation : Visiteur (Itération 2)"
    UC1_1("UC1.1 : Consulter la liste des articles publiés")
    UC1_2("UC1.2 : Lire un article publié complet")
    UC2_1("UC2.1 : Filtrer les articles par catégorie")
end

Visiteur -- UC1_1
Visiteur -- UC1_2
Visiteur -- UC2_1
UC1_2 ..> : extend UC1_1
UC2_1 ..> : extend UC1_1
```

3. **Étape 3 — Créer `docs/analyse/uml-cas-admin-iteration-2.md` :** Créez directement la vue de l'acteur `Admin` en Itération 2 (`Administrateur (Karim)` ➔ `UC2_2("UC2.2 : Gérer les catégories /admin/categories")`).
4. **Étape 4 — Créer `docs/analyse/uml-cas-sprint-2-iteration-2.md` :** Regroupez les 2 cas d'utilisation du Sprint 2 dans un bloc `systemBoundary "Périmètre : Sprint 2"` (`Visiteur -- UC2_1` et `Admin -- UC2_2`, avec lien vers `./uml-cas-sprint-1-iteration-1.md`).
5. **Étape 5 — Vérifier immédiatement dans VS Code :** Ouvrez l'aperçu Markdown (`Ctrl+Shift+V`) des 3 nouveaux fichiers et vérifiez que chaque diagramme s'affiche sans erreur et que les fichiers `-iteration-1.md` sont restés inchangés.

## 5. Livrable attendu
- **Fichiers créés :**
  - `docs/analyse/uml-cas-visiteur-iteration-2.md` ([référence]({{ site.depot_imitation_url }}/blob/main/sprint-02/docs/analyse/uml-cas-visiteur-iteration-2.md))
  - `docs/analyse/uml-cas-admin-iteration-2.md` ([référence]({{ site.depot_imitation_url }}/blob/main/sprint-02/docs/analyse/uml-cas-admin-iteration-2.md))
  - `docs/analyse/uml-cas-sprint-2-iteration-2.md` ([référence]({{ site.depot_imitation_url }}/blob/main/sprint-02/docs/analyse/uml-cas-sprint-2-iteration-2.md))

## 6. Glossaire
- **Incrément d'itération UML :** Nouveau fichier `-iteration-<N>.md` créé uniquement lorsqu'un diagramme change au Sprint `N`.
- **Vue par Acteur :** Diagramme regroupant les cas d'utilisation d'un acteur donné à une itération précise.
- **Vue par Sprint :** Diagramme regroupant uniquement les fonctionnalités à développer dans le sprint en cours.
- **Relation `extend` :** Lien montrant qu'un cas optionnel complète un cas de base existant.
