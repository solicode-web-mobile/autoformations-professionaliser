---
layout: tuto
title: "Rédaction d'un rapport de conformité DoD objectif"
sous_titre: "Vérifier l'achèvement d'un incrément selon la Definition of Done"
slug: "rapport-conformite-dod"
slug_domaine: "realisation-projet"
slug_ua: "cadrage-execution-sprint1"
permalink: /tutos/rapport-conformite-dod/
tuto_id: "T.351.232"
version: "normal"
ua: "UA.351.23"
maturite: "lab"
type: "tuto-atelier"
etape: 1001
nav_order: 2
simplified: true
en_construction: false
branche: "sprint1"
statut_realisation: "a_realiser"
---

## 1. Contexte & Enjeux
Une fonctionnalité n'est jamais « terminée » sur simple impression : elle doit satisfaire chaque critère de la **Definition of Done (DoD)** (code propre, séparation des couches, tests au vert, documentation à jour).

Cet atelier vous apprend à rédiger un rapport de conformité DoD factuel avant la Sprint Review.

## 2. Ce que vous devez apprendre
- Traduire une Definition of Done en checklist vérifiable binaire (`OK` / `KO`).
- Appuyer chaque point validé par une preuve concrète (résultat `php artisan test`, fichier livré).
- Repérer les écarts ou dettes techniques avant la démonstration.

## 3. Travail à faire
Effectuez les recherches nécessaires et produisez une fiche de synthèse ainsi qu'un diaporama **Marp** présentant la structure d'un rapport de conformité DoD.

Ancrez votre exemple de checklist sur le sujet de votre **Projet Technique individuel**.

## 4. Pistes de recherche active
- Quels critères doivent obligatoirement figurer dans la DoD d'un sprint Laravel ?
- Pourquoi un rapport DoD doit-il s'appuyer sur des preuves exécutables plutôt que sur une auto-évaluation subjective ?
- Que faire si un critère de la DoD échoue juste avant la Sprint Review ?

## 5. Livrables attendus & Critères de validation
- **Livrables attendus (sur votre dépôt, sous `tutoriels/realisation-projet/cadrage-execution-sprint1/rapport-conformite-dod/`) :**
  - Fiche de synthèse Markdown (`rapport-conformite-dod.md`).
  - Diaporama Marp (`presentation-rapport-conformite-dod.md`).
- **Critères de validation :**
  - [ ] Chaque critère DoD est formulé de manière binaire et vérifiable.
  - [ ] L'exemple est ancré sur votre Projet Technique individuel.
