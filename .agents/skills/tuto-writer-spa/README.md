# Skill : `tuto-writer-spa`

## Rôle
Définit les règles didactiques et techniques pour la rédaction et l'audit des tutoriels du domaine **Application SPA réactive avec Alpine.js** (`D.322.2`, Compétence `C.322`).

## Cas d'usage
- Rédaction d'ateliers et de tâches sur l'état réactif local (`x-data`), les événements (`@click`), l'affichage conditionnel (`x-show`, `x-if`) et la liaison (`x-model`, `x-bind`).

## Exemples de prompts
- « Rédige l'atelier de découverte d'Alpine.js pour `UA.322.21`. »
- « Ajoute un composant interactif `x-data` sur `/hello` dans une fiche `tuto-tache`. »

## Déroulement
1. Charger le socle transversal de `tuto-writer`.
2. Appliquer les règles `D.322.2` (réactivité déclarative sobre, zéro rechargement, ancrage Projet Technique vs TodoList).
3. Vérifier l'encodage UTF-8 sans BOM et le formatage colonne 0.

## Vérification
```powershell
node .agents/skills/skills-dev/scripts/validate-skills.cjs
```
