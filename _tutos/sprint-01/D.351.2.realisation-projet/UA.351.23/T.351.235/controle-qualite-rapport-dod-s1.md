---
layout: tuto
title: "Contrôle qualité final dans docs/qualite/rapport-dod-sprint-1.md"
sous_titre: "Vérifier la conformité à la Definition of Done avant la Sprint Review 1"
slug: "controle-qualite-rapport-dod-s1"
slug_domaine: "realisation-projet"
slug_ua: "cadrage-execution-sprint1"
permalink: /tutos/controle-qualite-rapport-dod-s1/
tuto_id: "T.351.235"
version: "normal"
ua: "UA.351.23"
maturite: "projet"
type: "tuto-tache"
etape: 1027
nav_order: 5
simplified: true
en_construction: false
branche: "sprint1"
statut_realisation: "a_realiser"
---

## 1. Prérequis
- **Base requise :** Rédaction d'un rapport de conformité DoD objectif.
- **Prérequis de projet :** Incrément Laravel du Sprint 1 développé et suite de tests `php artisan test` exécutée sur la branche `sprint1`.

## 2. Travail à Faire
Réalisez le contrôle qualité final du Sprint 1 et consignez les résultats vérifiés dans `docs/qualite/rapport-dod-sprint-1.md`.

## 3. Étapes de Réalisation
1. **Étape 1 — Créer le fichier de rapport :**
   Créez le dossier et le fichier depuis PowerShell :

```bash
mkdir -Force docs/qualite
echo "" > docs/qualite/rapport-dod-sprint-1.md
```

2. **Étape 2 — Contrôler chaque critère DoD :**
   Vérifiez et documentez :
   - La séparation en 2 couches (aucune requête Eloquent directe dans `HomeController` et `ArticleController`).
   - L'affichage des vues Blade sous Tailwind CSS / Preline UI et la gestion HTTP 404.
   - Le passage à 100 % des 11 tests PHPUnit (`php artisan test` sur `blog_laureats_test`).

## 4. Livrables & Critères de Validation
- **Livrables attendus :**
  - `docs/qualite/rapport-dod-sprint-1.md`
- **Critères de validation :**
  - [ ] Le rapport confirme le passage à 100 % des tests PHPUnit.
  - [ ] La conformité de l'architecture 2 couches et de la page 404 est attestée.
