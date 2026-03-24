# Florian — Claude Code Marketplace

Marketplace personnelle de plugins Claude Code.

## Plugins disponibles

| Plugin | Description | Catégorie |
|:-------|:------------|:----------|
| **azure-devops-pr-review** | Review de PR Azure DevOps via team d'agents (technique + fonctionnel) | Development |

## Installation

### 1. Ajouter la marketplace

```sh
/plugin marketplace add <owner>/<repo>
```

### 2. Installer un plugin

```sh
/plugin install azure-devops-pr-review@florian-marketplace
```

## Structure

```
plugins/
└── azure-devops-pr-review/    # Review PR Azure DevOps (2 agents parallèles)
```

## Structure d'un plugin

```
plugins/<nom-du-plugin>/
├── .claude-plugin/
│   └── plugin.json          # Métadonnées du plugin
├── skills/<nom-du-skill>/
│   ├── SKILL.md             # Skill (frontmatter YAML + instructions)
│   ├── metadata.json        # Métadonnées du skill
│   └── references/          # Détails externalisés
└── agents/                  # (optionnel) Agents spécialisés
```

## License

MIT
