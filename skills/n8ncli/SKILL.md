---
name: n8ncli
description: Piloter des workflows n8n en local avec la CLI @workflows-accelerator/n8n-cli : initialisation, pull, édition, validate, push, publish, environnements et références. Déclencheur : tout ce qui touche aux workflows n8n, à la synchronisation avec une instance ou à l'édition d'un workflow.
---

# Skill n8ncli

**Principe** : les workflows n8n deviennent du **TypeScript local** (fichiers `.workflow.ts`, écrits avec le SDK officiel `@n8n/workflow-sdk`). Tout se fait en local, et rien n'est envoyé sur l'instance avant d'avoir été validé.

## État initial

1. **Vérifier que la CLI est installée** : `n8ncli --help`. Sinon, proposer `npm i -g @workflows-accelerator/n8n-cli`.
   - **Windows** : si PowerShell bloque `n8ncli` (« l'exécution de scripts est désactivée »), utiliser `n8ncli.cmd`. Ne jamais modifier la politique d'exécution à la place de l'utilisateur.
   - Comparer la version installée (`n8ncli --version`) avec la dernière (`npm view @workflows-accelerator/n8n-cli version`).
2. **Repérer le projet** : le fichier `n8n/config/n8n-cli.json` existe-t-il ? Sinon, lancer `n8ncli init` (URL, variable d'environnement du jeton via `--access-token`, `--project-id`, `--env`).
   - Les identifiants sont stockés dans `~/.n8ncli-global.json`, sous le nom de l'environnement (par exemple `PROD`). **Ne JAMAIS afficher ni recopier un jeton** dans le chat.
3. **Tester la connexion** : `n8ncli environments test`.

## Le cycle de travail (par défaut pour toute modification)

`pull` → `status` / `diff` → **édition locale** (`n8n/workflows/*.workflow.ts`) → `validate` → `push --dry-run` → `push` → **vérification sur l'instance** → `publish` seulement si l'utilisateur le demande.

- **`validate` est OBLIGATOIRE** avant tout `push`. C'est une vérification locale rapide du schéma et des versions de nœuds.
- **`push --dry-run` d'abord** : relire le plan (nouveaux workflows, modifications, opérations sur les dossiers) avant l'envoi réel.
- **Conflit = code de sortie 3** : s'arrêter, afficher `status --json`, puis comparer avec `diff` pour distinguer un vrai changement d'une simple différence de mise en forme. Ne JAMAIS utiliser `--force` sans l'accord explicite de l'utilisateur.
- **Toujours vérifier après un `push`** : un « UPDATED » ne garantit pas que le contenu est arrivé. Contrôler sur l'instance (date de mise à jour, identifiant de version, contenu du nœud modifié) ou par une exécution de test.

## Commandes de référence

| Commande | Usage |
|---|---|
| `init` | Créer la configuration, les dossiers `n8n/workflows` et `n8n/references`, et le `.gitignore` |
| `projects` / `folders list` | Lister les projets et les dossiers |
| `pull [--hard]` | Télécharger les workflows et les convertir en TypeScript |
| `push [--dry-run] [--force] [--no-cache]` | Envoyer les modifications locales vers l'instance |
| `status [--json]` / `diff <fichier>` | État des fichiers par rapport à l'instance / différences détaillées |
| `validate [fichiers]` | Vérification locale du schéma et de la syntaxe |
| `exec <fichier>` | Exécuter réellement le workflow |
| `test <fichier> [--pin-data ...]` | Test local avec des données simulées |
| `execution` / `logs` / `debug <id>` | Inspecter une exécution et ses erreurs |
| `publish` / `unpublish <fichier>` | Activer / désactiver les déclencheurs en production |
| `sdk <section>` | Documentation du SDK (patterns, expressions, functions, rules, import, guidelines, design) |
| `nodes search` / `nodes types` / `nodes suggest` | Trouver des nœuds et obtenir leurs paramètres exacts |
| `environments` | Lister, tester, modifier ou supprimer les environnements |
| `--json` / `--config <chemin>` | Sortie JSON pour les scripts / configuration explicite |

## Recherche et découverte (le vrai travail de ce skill)

1. **Modèles** : lire `n8n/references/index.yaml`, puis les `.workflow.ts` de référence correspondants, et s'en inspirer.
2. **SDK** : `n8ncli sdk patterns`, `sdk rules`, `sdk expressions`. Ne jamais deviner la syntaxe.
3. **Nœuds** : `n8ncli nodes types n8n-nodes-base.gmail` donne les paramètres exacts. `nodes search` sert à la découverte.
4. **Refactorisation** : réécrire avec le SDK en gardant un `diff` lisible. Ne jamais supprimer un workflow sans l'accord explicite de l'utilisateur.

## Pièges connus et solutions

- **`n8ncli sdk` renvoie « Tool get_sdk_reference not found »** : lire la même documentation via l'outil MCP n8n `get_workflow_sdk_reference`.
- **Faux conflit après un premier `push`** : la CLI compare le fichier source avec la version réécrite par n8n, et la simple différence de mise en forme est vue comme une modification distante. Vérifier avec `diff` qu'aucun vrai changement n'a eu lieu, puis demander l'accord pour `--force`.
- **`push` affiche « UPDATED » sans rien changer** : mettre à jour le nœud avec l'outil MCP n8n `update_workflow` (opération `setNodeParameter`), puis vérifier le résultat sur l'instance.
- **Nom d'onglet Google Sheets introuvable** : le nom doit correspondre exactement, majuscules comprises. En cas de doute, lire les noms réels des onglets.
- **Modèle d'IA surchargé (erreur 503)** : activer `retryOnFail` (3 essais, 5 secondes d'intervalle) sur le nœud d'IA.

## Règles absolues

- **Aucun contact avec l'instance sans `pull` ou `push` explicite** : la validation locale passe toujours en premier.
- **Aucun jeton** dans les logs, les tags Git, les commits ou les réponses du chat.
- **Les workflows non publiés restent inactifs** : c'est l'utilisateur qui décide de `publish`.
- **Doute sur un nœud** (schéma manquant, nœud inconnu) : consulter `nodes types` et la documentation du SDK avant toute supposition.
- **Plusieurs environnements** : vérifier l'environnement actif (`--env`, par défaut celui de la configuration) avant chaque `push`.

## Quand ne PAS l'utiliser

- L'instance n8n n'a pas de dossier local synchronisé : utiliser directement le serveur MCP n8n.
- Le projet génère du JSON n8n brut sans le SDK : la validation est alors impossible. Demander d'abord de passer à des fichiers `.workflow.ts`.
