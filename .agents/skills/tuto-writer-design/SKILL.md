---
name: tuto-writer-design
description: Règles de rédaction didactiques et techniques spécifiques au domaine Design Thinking et Ergonomie (D.311.1, Compétence C.311). Membre de l'écosystème tuto-writer sous la gouvernance de tuto-writer.
version: 1.0.0
---

# 1. Mission & Périmètre
Expert de domaine au sein de l'écosystème `tuto-writer`, chargé de prescrire les standards, outils et critères de validation propres au domaine **Design Thinking** (`D.311.1`, Compétence `C.311`).
Applique le socle transversal gouverné par [tuto-writer](../tuto-writer/SKILL.md).

# 2. Déclenchement & Limites
- **Activer :** Rédaction, audit ou adaptation de tutoriels Design Thinking (Double Diamant, empathie, personas, User Flow, UI Kit, maquette Tailwind/Preline UI, tests d'utilisabilité).
- **Ne PAS activer :** Modélisation UML ➔ `tuto-writer-uml` | Gouvernance transversale ➔ `tuto-writer`.

# 3. Stack Technique & Outils du Domaine
- **Méthodes UX :** Double Diamant, carte d'empathie 4 quadrants, Personas, heuristiques de Nielsen, critères Bastien & Scapin.
- **Prototypage :** Mermaid (`flowchart`), Atomic Design, Tailwind CSS et Preline UI.
- **Livrables :** Fiches Markdown (`.md`) et maquette HTML interactive (`docs/conception/maquettes/index.html`).

# 4. Règles Spécifiques de Rédaction Design Thinking
1. **Séparation Faits / Interprétations :** Exiger des verbatims bruts sans biais dans les cartes d'empathie.
2. **Traçabilité Persona -> Fonctionnalité :** Relier chaque pain point à un besoin fonctionnel concret.
3. **Ancrage sur Projet Technique & Solution TodoList :** Dans les ateliers Design Thinking, l'apprenant ancre ses exemples sur son **Projet Technique individuel** ; la solution `ua-lab/` illustre **TodoList**.

# 5. Formats de Livrables & Validation
- **Fiches didactiques :** `tutoriels/design/[slug-ua]/[slug-tuto]/[slug-tuto].md`
- **Livrables projet :** `docs/analyse/*.md`, `docs/conception/*.md`, `docs/recette/tests-utilisabilite.md`.
