---
layout: tuto
title: "Rédiger l'ADR-01 et les schémas d'architecture du Blog"
sous_titre: "Formaliser l'architecture 2 couches, le modèle erDiagram et la séquence HTTP 200/404"
slug: "pratique-decision-architecture-adr"
slug_domaine: "architecture"
slug_ua: "architecture-deux-couches-adr"
permalink: /tutos/pratique-decision-architecture-adr/
tuto_id: "T.312.112"
version: "normal"
ua: "UA.312.11"
maturite: "projet"
type: "tuto-tache"
etape: 1002
nav_order: 2
simplified: true
en_construction: false
branche: "sprint1"
statut_realisation: "a_realiser"
---

## 1. Prérequis
- **Base requise :** Architecture 2 couches (Contrôleur ➔ Service ➔ Eloquent), format ADR, syntaxe Mermaid (`erDiagram`, `sequenceDiagram`).
- **Prérequis de projet :** Socle Laravel du **Blog des Lauréats** fonctionnel sur la branche `sprint1`.

## 2. Travail à Faire
Formalisez les choix d'architecture du Sprint 1 dans `docs/architecture/adr-01-architecture-couches.md` et modélisez la table `articles` ainsi que le flux HTTP complet (200 et 404) dans `docs/architecture/schema-donnees.md`.

## 3. Étapes de Réalisation
1. **Étape 1 — Créer les fichiers d'architecture :**
   Créez le dossier `docs/architecture` et les deux fichiers cibles depuis PowerShell :

```bash
mkdir -Force docs/architecture
echo "" > docs/architecture/adr-01-architecture-couches.md
echo "" > docs/architecture/schema-donnees.md
```

2. **Étape 2 — Rédiger `adr-01-architecture-couches.md` :**
   Documentez le Contexte, la Décision (Contrôleur mince IoC ➔ `ArticleService` ➔ `Article` Eloquent sous MySQL), les Conséquences et les Alternatives écartées.
3. **Étape 3 — Modéliser `schema-donnees.md` en Mermaid :**
   Ajoutez un bloc `erDiagram` décrivant tous les champs de la table `articles` (`id`, `title`, `slug`, `excerpt`, `content`, `author_name`, `reading_time`, `is_published`, `published_at`, `created_at`, `updated_at`) et un `sequenceDiagram` retraçant le flux HTTP nominal (200) et l'erreur 404.

## 4. Livrables & Critères de Validation
- **Livrables attendus :**
  - `docs/architecture/adr-01-architecture-couches.md`
  - `docs/architecture/schema-donnees.md`
- **Critères de validation :**
  - [ ] L'ADR-01 expose le contexte, la décision en 2 couches et les conséquences.
  - [ ] Le `erDiagram` liste tous les champs de `articles` avec leurs types.
  - [ ] Le `sequenceDiagram` couvre le cas nominal (200) et le cas introuvable (404).
