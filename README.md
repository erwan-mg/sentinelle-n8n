# Sentinelle : profilage de menaces avec n8n

Workflow n8n qui détecte les comportements suspects sur les comptes des employés d'une entreprise. Une même action ne pèse pas pareil selon l'historique de la personne : un **profil de confiance** module le score de risque donné par Gemini, et **un humain décide toujours** avant une sanction.

![Le workflow Sentinelle dans l'éditeur n8n](images/workflow.png)

## Points clés

- **27 nœuds, 2 déclencheurs** : un formulaire qui simule un événement de sécurité, et une tâche planifiée chaque lundi.
- **Score contextuel** : Gemini note le risque de 0 à 100, puis le score est multiplié selon la confiance accordée à l'utilisateur (de ×0,7 à ×2).
- **Humain dans la boucle** : l'utilisateur confirme lui-même une action douteuse par mail, et l'administrateur tranche les alertes graves par mail (attaque ou faux positif).
- **Un profil qui apprend** : chaque décision met à jour le score de suspicion de la personne, et la confiance revient avec le temps.
- **Traçabilité** : chaque événement est journalisé dans Google Sheets, et chaque alerte grave produit un rapport Google Docs.

## Comment ça marche

1. **Collecte** : un formulaire simule un événement (utilisateur, type d'événement, adresse IP, pays, appareil, volume en Mo, heure). Le workflow lit le profil et l'historique de l'utilisateur dans Google Sheets.
2. **Signal critique ?** Une action très grave (élévation de privilèges, sécurité désactivée, voyage impossible) passe directement en rouge, avec un score de 100.
3. **Niveau de risque** : sinon, Gemini donne une note de 0 à 100, multipliée selon le niveau de confiance de l'utilisateur.
4. **Trois chemins** :
   - 🟢 **Moins de 40** : l'action est autorisée.
   - 🟡 **De 40 à 69** : l'utilisateur confirme par mail que c'est bien lui (MFA). S'il refuse ou ne répond pas, on passe en rouge.
   - 🔴 **70 et plus** : un rapport Google Docs est créé et l'administrateur choisit par mail entre attaque et faux positif.
5. **Profilage** : le résultat est classé (incident ou faux positif), l'utilisateur est prévenu par mail, son profil est mis à jour et l'événement est ajouté au journal. La prochaine décision en tient compte.

Chaque lundi à 8 h, un second déclencheur retire 5 points aux profils sans incident depuis 7 jours.

## Installation

### Prérequis

- Une instance n8n (cloud ou auto-hébergée)
- Un compte Google pour Sheets, Docs et Gmail
- Une clé d'API Gemini
- [n8ncli](https://www.npmjs.com/package/@workflows-accelerator/n8n-cli) pour envoyer le workflow sur l'instance : `npm i -g @workflows-accelerator/n8n-cli`

### 1. Préparer le classeur Google Sheets

Créez un classeur avec quatre onglets. La première ligne de chaque onglet contient les noms de colonnes :

| Onglet | Colonnes |
|---|---|
| `PROFILS` | user_id, nom, email, pays_habituel, appareil_habituel, score_cumule, niveau, multiplicateur, restrictions, nb_incidents, nb_faux_positifs, dernier_incident, derniere_maj |
| `JOURNAL` | date, event_id, user_id, type_evenement, ip, pays, appareil, volume_mo, signal_critique, score_gemini, multiplicateur, score_final, niveau_risque, decision, raisons |
| `INCIDENTS` | date, event_id, user_id, type_evenement, score_final, raisons, rapport_doc, decision_admin, nouveau_score, nouveau_niveau |
| `FAUX POSITIFS` | mêmes colonnes que `INCIDENTS` |

Ajoutez quelques employés fictifs dans `PROFILS` pour tester.

### 2. Adapter le workflow

Dans [`workflow/Sentinelle - Profilage de menaces.workflow.ts`](workflow/), remplacez :

- `VOTRE_ID_GOOGLE_SHEETS` par l'identifiant de votre classeur (la partie de l'URL entre `/d/` et `/edit`) ;
- `admin@exemple.fr` par l'adresse de l'administrateur qui reçoit les alertes.

### 3. Envoyer le workflow sur n8n

```bash
n8ncli init          # URL de l'instance et jeton d'API
n8ncli validate      # vérification locale
n8ncli push --dry-run
n8ncli push
```

Dans n8n, associez ensuite vos identifiants Google Sheets, Google Docs, Gmail et Gemini aux nœuds concernés, puis activez le workflow.

## Contenu du dépôt

| Dossier | Contenu |
|---|---|
| [`workflow/`](workflow/) | Le workflow au format `.workflow.ts` (SDK `@n8n/workflow-sdk`) |
| [`skills/`](skills/) | Les 4 skills utilisées pour construire le workflow avec un agent IA : `n8ncli`, `doubt-driven-development`, `hostile-review`, `interview` |
| [`images/`](images/) | La capture d'écran du workflow |

## Outils utilisés

n8n, n8ncli, Gemini (Gemini Flash Latest), Gmail, Google Sheets et Google Docs.
