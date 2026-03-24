# Review Team Composition

## Table of Contents

1. [Agents](#agents)
2. [Azure DevOps Commands Reference](#azure-devops-commands-reference)
3. [Data Extraction Phase](#data-extraction-phase)
4. [Agent Launch Configuration](#agent-launch-configuration)
5. [Prompt Templates](#prompt-templates)
6. [Coordination Rules](#coordination-rules)
7. [Report Aggregation](#report-aggregation)
8. [PR Comment Posting](#pr-comment-posting)
9. [Shutdown and Cleanup](#shutdown-and-cleanup)

## Agents

| Agent | subagent_type | Role | Starts when |
|-------|--------------|------|-------------|
| technical-reviewer | `technical-reviewer` | Revue technique : SOLID, standards, syntaxe, sécurité, performance | Après extraction du diff |
| functional-reviewer | `functional-reviewer` | Revue fonctionnelle : adéquation US, critères d'acceptance, scope creep | Après extraction du diff + US |

Les deux agents tournent **en parallèle** — ils n'ont aucune dépendance l'un envers l'autre.

## Azure DevOps Commands Reference

### Récupérer les infos d'une PR

```bash
# Détails de la PR (titre, description, auteur, status, reviewers)
az repos pr show --id <PR_ID> --org https://dev.azure.com/<ORG> -p <PROJECT> -o json

# Diff complet de la PR (tous les fichiers modifiés)
az repos pr diff --id <PR_ID> --org https://dev.azure.com/<ORG> -p <PROJECT>
```

### Récupérer les work items liés

```bash
# Work items liés à la PR
az repos pr work-item list --id <PR_ID> --org https://dev.azure.com/<ORG> -p <PROJECT> -o json

# Détail d'un work item (pour les critères d'acceptance)
az boards work-item show --id <WI_ID> --org https://dev.azure.com/<ORG> -p <PROJECT> -o json
```

### Poster des commentaires sur la PR

```bash
# Créer un thread de commentaire général
az repos pr comment create --pr-id <PR_ID> --content "<commentaire>" --org https://dev.azure.com/<ORG> -p <PROJECT>
```

### Détection automatique de la PR depuis la branche courante

```bash
# Trouver la PR associée à la branche courante
CURRENT_BRANCH=$(git rev-parse --abbrev-ref HEAD)
az repos pr list --source-branch "$CURRENT_BRANCH" --org https://dev.azure.com/<ORG> -p <PROJECT> -o json --query "[0].pullRequestId"
```

## Data Extraction Phase

Avant de lancer les agents, le skill orchestrateur doit extraire :

### 1. Le diff de la PR

```bash
az repos pr diff --id <PR_ID> --org https://dev.azure.com/<ORG> -p <PROJECT>
```

Si le diff est trop volumineux (> 5000 lignes), le découper par fichier et résumer les fichiers non critiques (tests, migrations, configs auto-générées).

### 2. Les métadonnées de la PR

```bash
az repos pr show --id <PR_ID> --org https://dev.azure.com/<ORG> -p <PROJECT> -o json
```

Extraire : titre, description, auteur, branche source, branche cible.

### 3. Les User Stories liées

```bash
# Lister les work items
WI_IDS=$(az repos pr work-item list --id <PR_ID> --org https://dev.azure.com/<ORG> -p <PROJECT> -o json --query "[].id" -o tsv)

# Pour chaque work item, récupérer les détails
for WI_ID in $WI_IDS; do
  az boards work-item show --id $WI_ID --org https://dev.azure.com/<ORG> -p <PROJECT> -o json
done
```

Extraire pour chaque US :
- ID, titre, description
- Critères d'acceptance (champ `Microsoft.VSTS.Common.AcceptanceCriteria` ou description)
- État actuel

### 4. Détection du langage/framework

Depuis le diff et le repo :
- Analyser les extensions de fichiers modifiés
- Chercher des fichiers marqueurs : `composer.json` (PHP), `package.json` (JS/TS), `pom.xml` (Java), etc.
- Détecter la version du langage depuis la config

## Agent Launch Configuration

Lancer les deux agents **en parallèle** via `Agent` :

```
Agent(
  description: "<short description>",
  subagent_type: "<agent-type>",
  prompt: "<see prompt templates below>"
)
```

**IMPORTANT** : Les deux agents sont read-only (pas de modification de code), donc pas besoin de `bypassPermissions`.

## Prompt Templates

### technical-reviewer

```
Revue technique de la PR #{pr_id} — "{pr_title}"

## Contexte
- Auteur : {author}
- Branche : {source_branch} → {target_branch}
- Langage/Framework détecté : {language_framework}
- Version du langage : {language_version}

## Diff de la PR

{diff_complet}

## Instructions

Analyse ce diff selon ta checklist technique complète.
Pour chaque fichier modifié, lis le fichier source complet (pas seulement le diff) afin de comprendre le contexte.
Produis ton rapport au format spécifié dans tes instructions.

Quand tu as terminé, marque ta task comme completed.
```

### functional-reviewer

```
Revue fonctionnelle de la PR #{pr_id} — "{pr_title}"

## Contexte
- Auteur : {author}
- Branche : {source_branch} → {target_branch}
- Description de la PR : {pr_description}

## User Stories liées

{pour chaque US :}
### US-{wi_id} : {wi_title}

**Description :**
{wi_description}

**Critères d'acceptance :**
{acceptance_criteria}

**État :** {wi_state}
{fin pour chaque}

## Diff de la PR

{diff_complet}

## Instructions

Analyse ce diff par rapport aux User Stories listées ci-dessus.
Vérifie chaque critère d'acceptance un par un.
Si aucune US n'est liée, signale-le immédiatement comme problème bloquant.
Produis ton rapport au format spécifié dans tes instructions.

Quand tu as terminé, marque ta task comme completed.
```

## Coordination Rules

- **Parallélisme** : Les deux agents tournent en parallèle, aucun ne dépend de l'autre
- **Isolation** : Chaque agent produit son propre rapport indépendant
- **Pas de modification** : Aucun agent ne modifie le code — review only
- **Contexte complet** : Le diff ET les fichiers sources doivent être accessibles aux agents
- **Timeout** : Si un agent prend plus de 10 minutes, l'orchestrateur signale à l'utilisateur

## Report Aggregation

Après réception des deux rapports, l'orchestrateur produit un rapport unifié :

```markdown
# Review PR #{pr_id} — "{pr_title}"

## Verdict global

**[APPROVE / REQUEST_CHANGES / NEEDS_DISCUSSION]**

| Aspect | Score | Verdict |
|--------|-------|---------|
| Technique | X/100 | [APPROVE/REQUEST_CHANGES] |
| Fonctionnel | [Complète/Partielle] | [APPROVE/REQUEST_CHANGES] |

## Synthèse

[3-5 phrases résumant les conclusions des deux reviews]

---

## Revue Technique

[Rapport complet du technical-reviewer]

---

## Revue Fonctionnelle

[Rapport complet du functional-reviewer]
```

### Règles de verdict global

- **APPROVE** : Score technique >= 70 ET toutes les US sont complètes ET aucun problème critique
- **REQUEST_CHANGES** : Score technique < 70 OU US incomplètes OU problèmes critiques détectés
- **NEEDS_DISCUSSION** : Ambiguïtés dans les US OU scope creep significatif OU compromis technique nécessaire

## PR Comment Posting

Après validation par l'utilisateur, poster le rapport sur la PR :

```bash
# Poster le rapport agrégé comme commentaire général
az repos pr comment create \
  --pr-id <PR_ID> \
  --content "<rapport_agrégé>" \
  --org https://dev.azure.com/<ORG> \
  -p <PROJECT>
```

**IMPORTANT** : Toujours demander confirmation à l'utilisateur AVANT de poster sur la PR.

## Shutdown and Cleanup

Après agrégation du rapport et posting optionnel :

1. Vérifier que les deux agents ont terminé
2. Présenter le rapport unifié à l'utilisateur
3. Demander si l'utilisateur souhaite poster le rapport sur la PR
4. Si oui → poster via `az repos pr comment create`
5. Fin du skill
