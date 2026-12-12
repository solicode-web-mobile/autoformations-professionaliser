# Workspace Officiel IA : `agent-editeur-publication-n3`

**Fiche de Poste :** `.agents/fiche-poste/05-agent-editeur-publication-n3.yml`  
**Branche active :** `S1`  
**Rôle :** Audit Qualité (SSOT/Regex/DAG) & Publication Autoformation Jekyll N3 (`data-autoformation-n3`).

## 1. Sous-Modules Partagés
- `.agents/` : Règles, ressources et skills projet (`ai-spartel-workbench.git`, sparse-checkout `--no-cone`).
- `.base-agents/` : Compétences socle (`ai-base-workbench.git`, `agent-dev`, `skills-dev`).
- `core/` : Socle frontend partagé (`autoformation-core.git`).
- `data-n3/` : Référentiel YAML amont (`data-n3.git`).
- `data-projets/` : Suivi partagé (`taches-agents.md`, `backlog.md`, `workflow.md`).

## 2. Commandes de Synchronisation Agent
```powershell
# Synchroniser l'agent avec sa fiche de poste :
node .base-agents/skills/agent-dev/scripts/sync-agent.cjs

# Prévisualiser sans modifier :
node .base-agents/skills/agent-dev/scripts/sync-agent.cjs --dry-run

# Valider les compétences :
node .base-agents/skills/skills-dev/scripts/validate-skills.cjs
```

## 3. Skills Actifs
- **Socle (`.base-agents/skills/`) :** `agent-dev`, `skills-dev`.
- **Projet (`.agents/skills/`) :** `editeur-publication-n3`, `editeur-publication`, `jekyll-dev`, `referentiel-to-autoformation`, `writer`, `writer-n3`, `docs`.

## 4. Règles de Gouvernance Actives (`.agents/rules/`)
- `01-persona-editeur-publication-n3.md`
- `02-interaction.md`
- `03-collaboration-manifestes.md`
- `04-standards-qualite.md`
- `05-langue-style-a2.md`
- `06-pedagogie.md`
- `07-stack-n3.md`
- `08-phases-missions-frontieres.md`
