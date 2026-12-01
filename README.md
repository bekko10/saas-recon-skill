# saas-recon

Skill pour [Claude Code](https://docs.anthropic.com/en/docs/claude-code) qui automatise le **reverse engineering complet de sites et SaaS**, en guidant l'agent à travers 7 phases séquentielles de cartographie.

Basée sur la méthodologie validée dans le projet Clone NaiaFlow REA.

## Ce que fait cette skill

- Cartographie toutes les routes, composants et flux d'un SaaS/site
- Capture des screenshots catégorisés de chaque état de l'UI
- Documente les flux interactifs étape par étape (inscription, création, édition)
- Extrait les liens, matériaux et contenus de cours/tutoriels
- Analyse les vidéos promotionnelles pour découvrir le moteur/core du produit
- Enregistre tout dans Obsidian en format structuré
- Adapte le processus au type de SaaS (IA, e-commerce, LMS, B2B, social)

## Installation

Copiez le dossier `saas-recon/` dans le répertoire des skills de Claude Code :

```bash
# Linux/macOS
cp -r saas-recon/ ~/.claude/skills/

# Windows (PowerShell)
Copy-Item -Recurse saas-recon\ $env:USERPROFILE\.claude\skills\
```

## Utilisation

Dans Claude Code, utilisez l'un de ces déclencheurs :

- `mapeie este SaaS https://exemplo.com`
- `utilize a skill saas-recon`
- `clone este site`
- `reverse engineering de https://exemplo.com`
- `analise esta plataforma`

La skill guidera l'agent à travers les 7 phases automatiquement.

## Structure

```
saas-recon/
└── SKILL.md    # Instructions complètes de la skill (7 phases + checklist)
```

## Phases du RE

1. **Setup et Reconnaissance Initiale** — connexion, stack, structure de répertoires
2. **Cartographie des Routes et Structure** — découverte de toutes les pages
3. **Capture Systématique de Screenshots** — documentation visuelle complète
4. **Cartographie des Composants et UI** — catalogue de composants et design tokens
5. **Flux Interactifs** — documentation étape par étape de chaque flux
6. **Extraction de Contenu** — cours, tutoriels, liens, matériaux
7. **Analyse Vidéo + Enregistrement Final** — moteur/core du produit + consolidation dans Obsidian

## Licence

MIT