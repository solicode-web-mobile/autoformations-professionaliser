# Skill : `tuto-writer-tdd`

## Rôle
Définit les règles didactiques et techniques pour la rédaction et l'audit des tutoriels du domaine **Tests automatisés et TDD avec PHPUnit** (`D.331.1`, Compétence `C.331`).

## Cas d'usage
- Rédaction d'ateliers et de tâches sur PHPUnit sous Laravel (tests Unit, tests Feature HTTP, `RefreshDatabase`, Factories, `.env.testing`, `php artisan test`).

## Exemples de prompts
- « Rédige l'atelier PHPUnit sur `RefreshDatabase` et les Factories pour `UA.331.12`. »
- « Rédige la fiche `tuto-tache` pour tester `ArticleService` et les routes 200/404. »

## Déroulement
1. Charger le socle transversal de `tuto-writer`.
2. Appliquer les règles `D.331.1` (isolation `.env.testing`, couverture nominale et erreur, ancrage Projet Technique vs TodoList).
3. Vérifier l'encodage UTF-8 sans BOM et le formatage colonne 0.

## Vérification
```powershell
node .agents/skills/skills-dev/scripts/validate-skills.cjs
```
