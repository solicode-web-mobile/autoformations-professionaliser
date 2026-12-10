# Skill : `tuto-writer-design`

## Rôle
Définit les règles didactiques et techniques pour la rédaction et l'audit des tutoriels du domaine **Design Thinking et Ergonomie** (`D.311.1`, Compétence `C.311`).

## Cas d'usage
- Rédaction d'ateliers et de tâches sur le Double Diamant, l'empathie, les Personas, les User Flows Mermaid, l'UI Kit Tailwind/Preline UI et les tests d'utilisabilité.

## Exemples de prompts
- « Rédige le tutoriel d'atelier sur les tests d'utilisabilité (Nielsen et Bastien & Scapin) pour `UA.311.13`. »
- « Audite la fiche `maquette-page-accueil.md` selon les règles Design Thinking. »

## Déroulement
1. Charger le socle transversal de `tuto-writer`.
2. Appliquer les règles `D.311.1` (séparation faits/interprétations, traçabilité Persona, ancrage Projet Technique vs TodoList).
3. Vérifier l'encodage UTF-8 sans BOM et le formatage colonne 0.

## Vérification
```powershell
node .agents/skills/skills-dev/scripts/validate-skills.cjs
```
