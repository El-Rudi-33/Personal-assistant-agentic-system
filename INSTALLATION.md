# Installation pas à pas

Pour quelqu'un qui n'a jamais utilisé GitHub ni Claude Code. Faites les étapes dans l'ordre ; chacune se vérifie avant de passer à la suivante.
Le plus simple est de les faire sur un ordinateur. Ensuite, tout marche aussi depuis le téléphone.

Bloqué à une étape ? Ouvrez une conversation normale sur claude.ai et écrivez : « Je débute. Je suis l'étape N de ce guide et je bloque ici : … Guide-moi une action à la fois. » Collez l'étape en question.

## Étape 1 : créer votre compte GitHub

GitHub est l'endroit où vos fichiers seront gardés, dans un espace privé. C'est gratuit.

1. Allez sur github.com et cliquez sur **Sign up**.
2. Entrez votre adresse e-mail, un mot de passe et un nom d'utilisateur (par exemple `prenom-nom`).
3. GitHub vous envoie un code par e-mail : entrez-le.
4. S'il vous propose une formule payante, choisissez la formule gratuite (**Free**).

**C'est bon si :** vous êtes connecté et voyez votre page d'accueil GitHub.

## Étape 2 : copier le gabarit dans un dépôt privé

Un « dépôt » est un dossier en ligne. Vous allez créer le vôtre, à partir de ce gabarit.

1. Revenez sur la page de ce gabarit sur GitHub.
2. Cliquez sur le bouton vert **Use this template**, puis sur **Create a new repository**.
3. **Owner** : votre nom d'utilisateur. **Repository name** : `mon-agent`.
4. Cochez **Private**. C'est important : vos rendez-vous, vos contacts et votre budget y seront stockés.
5. Cliquez sur **Create repository**.

**C'est bon si :** vous voyez votre dépôt `mon-agent`, avec le mot **Private** à côté de son nom.

## Étape 3 : prendre un abonnement Claude

Claude Code, l'agent, est inclus dans les abonnements payants de Claude (Pro ou Max), pas dans la version gratuite.

1. Allez sur claude.ai et créez un compte (ou connectez-vous).
2. Prenez un abonnement Pro (ou plus).

**C'est bon si :** claude.ai/code s'ouvre et vous propose de commencer.

## Étape 4 : brancher GitHub sur Claude Code

Claude Code doit pouvoir lire et écrire dans votre dépôt. Cela se fait en deux autorisations.

**4a. Relier vos deux comptes**
1. Allez sur claude.ai/code.
2. Il vous propose de connecter GitHub (sinon, allez sur claude.ai/connect-github). Cliquez dessus.
3. GitHub s'ouvre et demande d'autoriser Claude : cliquez sur **Authorize**.

**4b. Donner accès à votre dépôt, et seulement à lui**
1. Claude vous propose ensuite d'installer l'application Claude sur GitHub (sinon, allez sur github.com/apps/claude et cliquez sur **Install** ou **Configure**).
2. Choisissez votre compte.
3. Cochez **Only select repositories**, puis choisissez `mon-agent`. Ainsi, Claude n'a accès qu'à ce dépôt.
4. Cliquez sur **Install** (ou **Save**).

**C'est bon si :** sur claude.ai/code, `mon-agent` apparaît dans la liste des dépôts que vous pouvez choisir.

## Étape 5 : la première conversation

1. Sur claude.ai/code, choisissez le dépôt `mon-agent`.
2. Écrivez : « On commence. »
3. L'agent vous demande si vous avez déjà utilisé un agent : répondez « non ». Il vous guide ensuite question par question (prénom, ville, domaines, budget, heure du brief), puis vous faites ensemble votre première commande.

**C'est bon si :** l'agent vous dit qu'il a enregistré votre configuration. Dans votre dépôt sur GitHub, le fichier `Profil.md` contient votre prénom.

## Étape 6 : sur le téléphone

1. Installez l'appli Claude et connectez-vous avec le même compte. Ou ouvrez claude.ai/code dans le navigateur du téléphone.
2. Ouvrez Claude Code, choisissez `mon-agent`, et parlez-lui. Pour la voix, appuyez sur le micro du clavier.

## Si ça bloque

| Ce que vous voyez | Ce qu'il faut faire |
|---|---|
| `mon-agent` n'apparaît pas dans Claude Code | refaites l'étape 4b : le dépôt n'est pas dans la liste « Only select repositories » |
| l'agent dit qu'il ne peut pas enregistrer (accès refusé, « push » refusé) | même chose : étape 4b, puis recommencez une conversation |
| pas de bouton **Use this template** | prévenez la personne qui vous a donné le gabarit |
| l'agent semble perdu | « Relis `AGENTS.md` et recommence. » |
| une erreur de l'agent dans un fichier | « Annule ta dernière modification. » GitHub garde toutes les versions |
