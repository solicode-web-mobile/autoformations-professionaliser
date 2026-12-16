# Workspace Officiel : editeur-publication-n3

**Rôle :** Producteur Didactique d'Autoformation & Webmestre Jekyll N3  
**Phase :** Phase 12 N3 : Audit Qualité (SSOT/Regex/DAG) & Publication  
**Fiche de Poste :** `.agents/fiche-poste/05-agent-editeur-publication-n3.yml`

---

## 1. Mission Principale
Rédige les supports finaux et publie le portail web d'autoformation Jekyll N3 (exclude: ['data'] et diaporamas Marp) selon trois modalités : UA-lab non guidé (Itération 1 dès Phases 06-08), UA-lab guidé (après Phase 10) et UA-tuto (après Phase 11).

---

## 2. Installation du Site Jekyll (Uniquement le Sous-Module `core`)

Pour faire fonctionner le site Jekyll localement sans cloner les sous-modules IA et Data-Hubs, initialisez **uniquement** le sous-module `core` (`autoformation-core.git`) :

```powershell
git clone https://github.com/solicode-web-mobile/autoformations-professionaliser.git
cd autoformations-professionaliser
git submodule update --init core
bundle install
bundle exec jekyll serve
```

Si ce dépôt est déjà monté dans le Hub `ai-spartel-workbench/autoformation-n3/` et que tous les sous-modules ont été initialisés par erreur :

```powershell
git -C autoformation-n3 submodule deinit -f .agents .base-agents data-projets data-n3 data-solution-n3 consultation-yml
git -C autoformation-n3 submodule update --init core
```

---

## 3. Initialisation & Synchronisation du Poste Agent (Optionnel — Mode Autonome)

Cet espace de travail a été amorcé par la compétence **`ai-workbench`** (Jour 0).  
Pour équiper complètement cet agent (compétences métiers et sous-modules partagés), exécutez la compétence socle **`agent-dev`** :

```powershell
# Commande impérative d'équipement et de synchronisation :
node .base-agents/skills/agent-dev/scripts/sync-agent.cjs
```

Cette commande effectue automatiquement :
1. La lecture de la fiche de poste `.agents/fiche-poste/05-agent-editeur-publication-n3.yml`.
2. La synchronisation des compétences socle (`.base-agents/skills/`) et des compétences projet (`.agents/skills/`).
3. Le montage et la mise à jour des sous-modules partagés déclarés (`.agents/`, `data-projets/`, `data-n3/`, `data-realisation-n3/`, `core/`) en **mode complet direct (zéro Sparse-Checkout)**.

---

## 4. Commandes Utiles de l'Agent

### Vérifier la synchronisation (mode prévisualisation) :
```powershell
node .base-agents/skills/agent-dev/scripts/sync-agent.cjs --dry-run
```

### Ajouter ou retirer une compétence :
```powershell
node .base-agents/skills/agent-dev/scripts/install-skill.cjs <nom-competence>
node .base-agents/skills/agent-dev/scripts/uninstall-skill.cjs <nom-competence>
```

### Valider la conformité des compétences (Audit Statique) :
```powershell
node .base-agents/skills/skills-dev/scripts/validate-skills.cjs
```

---

## 5. Règles de Gouvernance Actives (`.agents/rules/`)
Les règles de gouvernance directes sont extraites dans `.agents/rules/` :
- `01-persona-editeur-publication-n3.md`
- `02-interaction.md`
- `03-collaboration-manifestes.md`
- `04-standards-qualite.md`
- `05-langue-style-a2.md`
- `06-pedagogie.md`
- `07-stack-n3.md`
- `08-phases-missions-frontieres.md`

> [!WARNING]
> Conformément à la Règle 02 de gouvernance (et Règle 04), l'agent ne doit jamais exécuter de commit ou push de façon autonome. Seul le Concepteur humain valide et déclenche les opérations de publication Git.
