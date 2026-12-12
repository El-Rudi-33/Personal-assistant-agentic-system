# Installation pas à pas

Pour quelqu'un qui n'a jamais utilisé GitHub ni Claude Code. Faites les étapes dans l'ordre ; chacune se vérifie avant de passer à la suivante.
Les écrans de GitHub sont en anglais : à chaque bouton, on vous donne son nom exact et ce qu'il veut dire.
Le plus simple est de les faire sur un ordinateur. Ensuite, tout marche aussi depuis le téléphone.

## Ce que vous seul pouvez faire

L'agent fait tout le reste, mais ces actions demandent vos comptes, vos mots de passe ou votre accord :

| Quand | Action | Étape |
|---|---|---|
| au début | créer le compte GitHub | 1 |
| au début | copier le gabarit dans un dépôt **privé** | 2 |
| au début | prendre l'abonnement Claude | 3 |
| au début | relier GitHub à Claude et donner accès au dépôt | 4 |
| au début | ouvrir la première conversation, répondre aux questions | 5 |
| au démarrage | dire « oui » au brief du matin (l'agent crée la tâche) | 7 |
| si vous voulez | brancher agenda ou e-mails (connecteurs) | 8 |
| si vous voulez | créer le compte Supadata et enregistrer la clé | 9 |
| au quotidien | exporter le relevé de votre banque et le donner à l'agent | — |
| au quotidien | confirmer chaque action vers l'extérieur (envoi, invitation…) | — |

Bloqué à une étape ? Ouvrez une conversation normale sur claude.ai et écrivez : « Je débute. Je suis l'étape N de ce guide et je bloque ici : … Guide-moi une action à la fois. » Collez l'étape en question.

## Étape 1 : créer votre compte GitHub

GitHub est l'endroit où vos fichiers seront gardés, dans un espace privé. C'est gratuit.

1. Allez sur github.com et cliquez sur **Sign up** (« s'inscrire »).
2. Entrez votre adresse e-mail, un mot de passe et un nom d'utilisateur (par exemple `prenom-nom`).
3. GitHub vous envoie un code par e-mail : entrez-le.
4. S'il vous propose une formule payante, choisissez la formule gratuite (**Free**).

**C'est bon si :** vous êtes connecté et voyez votre page d'accueil GitHub.

## Étape 2 : copier le gabarit dans un dépôt privé

Un « dépôt » est un dossier en ligne. Vous allez créer le vôtre, à partir de ce gabarit.

1. Ouvrez la page du gabarit : https://github.com/El-Rudi-33/Personal-assistant-agentic-system
2. Cliquez sur le bouton vert **Use this template** (« utiliser ce modèle »), puis sur **Create a new repository** (« créer un nouveau dépôt »).
3. **Owner** (« propriétaire ») : votre nom d'utilisateur. **Repository name** (« nom du dépôt ») : `mon-agent`.
4. Cochez **Private** (« privé »). C'est important : vos rendez-vous, vos contacts et votre budget y seront stockés.
5. Cliquez sur **Create repository** (« créer le dépôt »).

**C'est bon si :** vous voyez votre dépôt `mon-agent`, avec le mot **Private** à côté de son nom.

## Étape 3 : prendre un abonnement Claude

Claude Code, l'agent, est inclus dans les abonnements payants de Claude (Pro ou Max), pas dans la version gratuite.

1. Allez sur claude.ai et créez un compte (ou connectez-vous).
2. Prenez un abonnement Pro (ou plus). Les prix sont sur claude.ai/pricing.

**C'est bon si :** claude.ai/code s'ouvre et vous propose de commencer.

## Étape 4 : brancher GitHub sur Claude Code

Claude Code doit pouvoir lire et écrire dans votre dépôt. Cela se fait en deux autorisations.

**4a. Relier vos deux comptes**
1. Allez sur claude.ai/code.
2. Il vous propose de connecter GitHub (sinon, allez sur claude.ai/connect-github). Cliquez dessus.
3. GitHub s'ouvre et demande d'autoriser Claude : cliquez sur **Authorize** (« autoriser »).

**4b. Donner accès à votre dépôt, et seulement à lui**
1. Claude vous propose ensuite d'installer l'application Claude sur GitHub (sinon, allez sur github.com/apps/claude et cliquez sur **Install**, « installer », ou **Configure**, « régler »).
2. Choisissez votre compte.
3. Cochez **Only select repositories** (« seulement les dépôts choisis »), puis choisissez `mon-agent`. Ainsi, Claude n'a accès qu'à ce dépôt.
4. Cliquez sur **Install** (ou **Save**, « enregistrer »).

**C'est bon si :** sur claude.ai/code, `mon-agent` apparaît dans la liste des dépôts que vous pouvez choisir.

## Étape 5 : la première conversation

1. Sur claude.ai/code, Claude Code vous demande de choisir un dépôt (*repository*) avant d'écrire : choisissez `mon-agent`.
2. Écrivez : « On commence. »
3. L'agent vous demande si vous avez déjà utilisé un agent : répondez « non ». Il vous guide ensuite question par question (prénom, ville, domaines, budget, heure du brief), puis vous faites ensemble votre première commande.

**C'est bon si :** l'agent vous dit qu'il a enregistré votre configuration. Sur github.com, dans `mon-agent`, le fichier `Profil.md` contient votre prénom.

## Étape 6 : sur le téléphone

1. Installez l'appli Claude et connectez-vous avec le même compte. Ou ouvrez claude.ai/code dans le navigateur du téléphone.
2. Ouvrez Claude Code, choisissez `mon-agent`, et parlez-lui. Pour la voix, appuyez sur le micro du clavier.

## Étape 7 : le brief du matin (recommandé)

Chaque matin, une conversation s'ouvre toute seule et vous prépare un résumé : rendez-vous, tâches, objectifs.

1. Pendant la première conversation, l'agent vous le propose. Répondez « oui » : il crée la tâche planifiée (une conversation programmée chaque jour à l'heure choisie).
2. Plus tard, vous pouvez aussi lui dire : « Crée la tâche planifiée de mon brief du matin. »
3. S'il ne peut pas la créer lui-même : en attendant, dites-lui « Mon brief » chaque matin, vous aurez le même résumé.

**C'est bon si :** le lendemain matin, une conversation avec votre brief vous attend dans l'appli Claude.

## Étape 8 : brancher votre agenda ou vos e-mails (facultatif)

L'agent peut lire votre agenda Google ou vos e-mails. Il n'envoie, n'accepte et ne crée rien sans votre confirmation : c'est écrit dans ses règles.

1. Allez sur claude.ai/customize/connectors (les « connecteurs » de Claude).
2. Choisissez le service (par exemple Google Agenda) et suivez les écrans pour l'autoriser.
3. Ouvrez une **nouvelle** conversation sur `mon-agent` : les connecteurs sont lus au démarrage.

**C'est bon si :** « Qu'est-ce que j'ai demain dans mon agenda Google ? » donne vos vrais rendez-vous.

## Étape 9 : résumer des vidéos YouTube (facultatif)

YouTube bloque souvent les assistants comme Claude. Pour résumer une vidéo à partir de son lien, il faut un service qui récupère le texte de la vidéo : Supadata. Sans lui, vous pouvez toujours coller le texte de la vidéo (sur YouTube, plus facile sur ordinateur : « … Plus », puis « Afficher la transcription »).

1. Créez un compte sur supadata.ai. Regardez leurs prix sur leur site.
2. Dans votre espace Supadata, copiez votre clé d'API (une longue suite de caractères, qui sert de mot de passe pour le service).
3. Dites à l'agent : « Active les vidéos. » S'il peut, il affiche un formulaire sécurisé où coller la clé.
4. Sinon, enregistrez-la vous-même dans Claude Code. L'« environnement », c'est l'ordinateur en ligne où travaille l'agent ; il a des réglages où l'on range les clés en sécurité :
   - ouvrez le menu de l'environnement, en haut de la conversation, puis **Edit** (« modifier ») ;
   - dans **Network secrets** (« secrets réseau »), ajoutez une ligne avec cette fiche :

     | Champ | À recopier |
     |---|---|
     | adresse (*host*) | `api.supadata.ai` |
     | nom (*header*) | `x-api-key` |
     | valeur | votre clé Supadata |

   - enregistrez, puis ouvrez une nouvelle conversation : la clé n'est lue qu'au démarrage.

Ne collez jamais la clé dans la conversation.

**C'est bon si :** « Ajoute cette vidéo à mon wiki : <lien YouTube> » donne un résumé dans le wiki.

## Si ça bloque

| Ce que vous voyez | Ce qu'il faut faire |
|---|---|
| `mon-agent` n'apparaît pas dans Claude Code | refaites l'étape 4b : le dépôt n'est pas dans la liste « Only select repositories » |
| l'agent dit qu'il ne peut pas enregistrer (accès refusé, « push » refusé) | même chose : étape 4b, puis recommencez une conversation |
| pas de bouton **Use this template** | prévenez la personne qui vous a donné le gabarit |
| la vidéo n'est pas résumée | étape 9 ; en attendant, collez le texte de la vidéo |
| l'agent semble perdu | « Relis `AGENTS.md` et recommence. » |
| une erreur de l'agent dans un fichier | « Annule ta dernière modification. » GitHub garde toutes les versions |
