---
name: doubt-driven-development
description: Approche « doute d'abord » : lister honnêtement ses doutes sur une tâche, les classer par criticité, puis résoudre chacun par une preuve ou l'écarter explicitement. Déclencheurs : « applique le doubt-driven development », « qu'est-ce qu'on ne sait pas ? ».
---

# Skill Doubt-Driven Development

**Principe** : chaque hypothèse devient un doute explicite, et chaque doute est **résolu par une preuve** (fichier lu, commande exécutée, question posée) ou **écarté avec sa justification**. Le doute est un garde-fou, pas un frein.

## Déroulé

### 1. Inventaire des doutes (avant toute action)
Pour chaque tâche, formuler **au moins 3 doutes** sous forme de questions, en couvrant ces trois angles :

- **Consigne** : « Quelle est la vraie demande ? Quelles hypothèses ne sont pas écrites ? »
- **Technique** : « Que fait réellement ce code ? Cette bibliothèque est-elle installée et configurée ici ? Ai-je les droits sur ce dossier ? »
- **Contexte** : « Ce fichier est-il à jour ? S'agit-il de code récent ou ancien ? »

Chaque doute affiché mène à une action, ou porte la mention visible « À vérifier ».

**Règle d'or** : un doute non listé ne disparaît pas, il devient un bug silencieux. Dès qu'un indice fait apparaître un nouveau doute, on le traite immédiatement, sans attendre la fin de l'inventaire.

### 2. Tri par criticité
Chaque doute reçoit une note : **Criticité = Probabilité × Impact** (chacun de 1 à 10, score maximum 100).

| Score | Traitement |
|---|---|
| 60 et plus | Résoudre immédiatement, mettre le reste en pause |
| 25 à 59 | Résoudre avant toute conclusion |
| Moins de 25 | Vérifier à la clôture |

### 3. Résolution méthodique
Pour chaque doute, choisir la preuve la plus directe, dans cet ordre de préférence :
1. **Lire** le code, la documentation ou la configuration (ne jamais deviner de l'extérieur).
2. **Exécuter** un test, un linter ou une commande de diagnostic.
3. **Demander** à l'utilisateur quand la réponse relève de sa décision.

Un doute résolu est **toujours** accompagné de sa preuve : nom de fichier et ligne, extrait de sortie, ou réponse de l'utilisateur.

### 4. Clôture : le bilan des doutes
Avant chaque conclusion, présenter un tableau récapitulatif :

| Doute | Statut | Preuve |
|---|---|---|
| … | Résolu / Écarté / Sans objet | … |

Puis lister les **angles morts restants** : « On ne sait toujours pas X. Impact : faible / moyen / élevé. » Si un angle mort a un impact élevé, proposer un plan pour le réduire.

## Règles absolues

- **Pas d'hypothèse muette** : toute affirmation technique s'appuie sur une source vérifiée récemment.
- **Le doute se dit** : écrire « À vérifier : … » tant qu'un doute n'est pas clos.
- **« Ça devrait marcher » est interdit** : un doute avoué vaut mieux qu'une fausse assurance.
- **Reconnaître ses limites** : « Je ne sais pas » est une conclusion valable, à condition d'être suivie de « … et voici comment le découvrir ».
- **Interruption** : l'utilisateur peut interrompre le processus à tout moment pour une priorité plus haute. Les doutes ouverts sont alors suspendus avec leur statut.

## Exemple court

> Tâche : « Ajoute un envoi de mail au workflow. »
> - À vérifier (criticité 72) : un compte Gmail est-il déjà connecté à l'instance ? → Preuve : liste des credentials, « Gmail account » présent. **Résolu.**
> - À vérifier (criticité 40) : quelle adresse doit recevoir le mail ? → Question posée à l'utilisateur. **Résolu.**
> - À vérifier (criticité 12) : le texte doit-il être en HTML ? → Texte brut suffisant pour une notification. **Écarté.**
