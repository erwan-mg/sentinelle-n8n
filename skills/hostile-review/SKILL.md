---
name: hostile-review
description: Relecture hostile et systématique : jouer un auditeur adverse qui part du principe que le code, le document ou le design CACHE des défauts. Déclencheurs : « fais une review hostile de … », « attaque ceci ».
---

# Skill Hostile Review

**Point de départ** : le livrable contient des défauts. La bonne foi ne suffit pas, et une version « qui a l'air correcte » non plus. L'objectif est de trouver les failles AVANT que quelqu'un d'autre ne les trouve : un attaquant, un utilisateur mécontent, ou la personne qui fera la maintenance à 2 h du matin.

## Démarche en 4 passes

### 1. Cartographie (comprendre avant d'attaquer)
En 3 points maximum : l'objectif annoncé, le flux de données (entrée → traitement → sortie) et la surface d'attaque. Tout ce qui reste flou devient un doute.

### 2. Attaque par axes
Choisir **au moins 3 axes** adaptés à la cible, et poser à chacun des questions hostiles.

**Code**
- **Sécurité** : des secrets dans le code ou la configuration ? Une injection possible (SQL, shell, template, prompt) ? Les données sont-elles échappées ? CORS, CSRF ?
- **Autorisations** : les droits sont-ils vérifiés à CHAQUE point d'entrée ? Une règle trop permissive, du type « tout le monde est admin par défaut » ?
- **Concurrence** : l'ordre des opérations est-il garanti ? Transactions, verrous, idempotence ?
- **Gestion des erreurs** : erreurs ignorées (catch vide), logs en clair, trace d'erreur affichée à l'utilisateur, solution de repli dangereuse ?
- **Cas limites** : entrée vide ? entrée énorme ? coupure réseau en plein traitement ? Unicode, fuseaux horaires, division par zéro, mémoire ?

**Workflow d'automatisation (n8n, Make…)**
- Que se passe-t-il si un service externe (IA, API, mail) ne répond pas ou renvoie un format inattendu ?
- Un nœud peut-il recevoir zéro élément, ou plusieurs au lieu d'un ?
- Les données venant de l'extérieur sont-elles traitées comme des données, et jamais comme des instructions ?
- Une attente (validation humaine, délai) a-t-elle un comportement défini en cas d'absence de réponse ?

**Design / architecture**
- Un point unique de défaillance ? Une montée en charge qui n'est qu'une façade ? Un état stocké là où il ne devrait pas l'être ? Une dépendance « temporaire » installée depuis 3 ans ?

**Documentation / spécification**
- Des contradictions internes ? Des termes définis mais jamais utilisés ? Un « à définir plus tard » qui cache une obligation ?

### 3. Des preuves, pas des impressions
Chaque problème trouvé suit exactement ce format :

`Emplacement → Constat → Impact → Reproduction minimale → Correction proposée`

Sans reproduction, ce n'est qu'une hypothèse : la ranger dans « À vérifier ».

### 4. Verdict chiffré
- **Tableau des problèmes**, classés par criticité : Critique / Majeur / Mineur / Détail.
- **Verdict final** :
  - **Bloquant** : au moins un problème critique ;
  - **À corriger avant livraison** ;
  - **Acceptable avec réserves** ;
  - **Validé malgré une relecture hostile** : aucun problème, et tous les axes ont été poussés.
- **Bilan des hypothèses** du relecteur (voir le skill `doubt-driven-development`) : ce que le relecteur a lui-même démontré, et ce qu'il a seulement supposé.

## Règles absolues

- **Honnêteté totale** : si un axe ne donne rien, le DIRE et expliquer pourquoi (« rien à signaler sur la concurrence, car le traitement est séquentiel »). Passer un axe sous silence est un défaut de la relecture.
- **Hostile envers les défauts, jamais envers la personne** : aucune accusation de négligence. L'auteur est un allié, on cherche ensemble.
- **Ordre de priorité** : sécurité > données > fiabilité > performance > lisibilité.
- **Interruption** : l'utilisateur peut arrêter la relecture à tout moment ou demander de se concentrer sur un axe précis.
- **Toujours conclure par la suite** : indiquer ce qu'une relecture encore plus poussée ferait (outils automatiques, tests aléatoires ciblés, audit des dépendances).

---

À combiner avec `doubt-driven-development` : chaque problème trouvé devient un doute à résoudre par une preuve, ou à écarter avec sa justification.
