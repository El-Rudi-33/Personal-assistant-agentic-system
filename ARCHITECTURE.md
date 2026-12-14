# Architecture du système

Ce document décrit comment le système est construit : les couches, chaque dossier, chaque fichier, et le trajet d'une demande. Il décrit le gabarit complet, même si des domaines sont en pause ou exclus.
Pour l'installer et s'en servir, lisez le `README.md`. Ici, c'est la carte du moteur.

## En une phrase

Un dépôt GitHub privé contient des dossiers de fichiers texte. Un agent (Claude Code) les lit pour savoir quoi faire, et les écrit pour ranger vos informations.
Il n'y a pas d'application, pas de base de données, pas de code : les règles et les données sont du texte qu'on peut lire et corriger.

## D'où vient la méthode

La méthode vient de Jake Van Clief : *Interpretable Context Methodology: Folder Structure as Agentic Architecture* (Van Clief et McDermott, 2026, https://arxiv.org/abs/2603.16021).
L'idée : au lieu d'un programme qui orchestre l'agent, c'est la structure des dossiers qui le guide. Un seul agent, qui lit le bon fichier au bon moment, suffit.
Ce gabarit applique l'idée à la vie personnelle : une carte à l'entrée, et un fichier de règles par dossier.

## Les trois pièces

| Pièce | Où | Rôle |
|---|---|---|
| Les fichiers | un dépôt GitHub **privé** | la mémoire : règles et données. La seule source de vérité |
| L'agent | Claude Code (sur claude.ai/code, l'appli mobile ou l'ordinateur) | lit les règles, écrit les données, répond |
| Vous | le téléphone ou l'ordinateur, au clavier ou à la voix | donnez les informations, validez ce qui sort vers l'extérieur |

L'agent ne garde rien en mémoire d'une conversation à l'autre. Tout ce qu'il sait est dans les fichiers.
C'est voulu : vous pouvez ouvrir un dossier et voir exactement ce qu'il sait, et le corriger.

## Le premier démarrage

Avant, hors de l'agent : le compte GitHub, la copie privée du gabarit et le branchement de GitHub sur Claude Code (`INSTALLATION.md`, étapes 1 à 4). L'agent ne peut pas guider ces étapes : il n'a pas encore accès au dépôt. Sa première action est de vérifier qu'il peut y enregistrer.

À la première conversation, `Profil.md` contient encore « [à remplir] ». La carte dit alors à l'agent de lancer le skill `premier-demarrage`.
Il demande d'abord si vous avez déjà utilisé un agent :

- **Mode guidé** (débutant) : une question par message, chaque mot technique expliqué, une réponse proposée par défaut. Puis une première commande faite ensemble, la voix, le brief du matin expliqué clic par clic, et trois phrases de secours.
- **Mode rapide** (habitué) : un seul message à remplir, puis un résumé de l'architecture et des points d'extension.

Dans les deux cas : `Profil.md` est rempli, les exemples sont supprimés, chaque domaine reçoit un état dans `Profil.md` : actif, plus tard (en pause) ou non. Aucun dossier n'est supprimé : la carte et le brief lisent cet état, et « active le budget » remet un domaine en route, et tout est enregistré dans GitHub.

## Les couches de contexte

L'agent ne lit pas tout. Il lit par couches, de la plus générale à la plus précise, et s'arrête dès qu'il a ce qu'il faut.

| Couche | Fichier | Quand l'agent le lit | Contenu |
|---|---|---|---|
| 0. Entrée | `CLAUDE.md` | à chaque conversation, automatiquement | deux lignes : `@AGENTS.md` et `@Profil.md` (charge la carte et le profil) |
| 1. Carte | `AGENTS.md` | à chaque conversation | les dossiers, la table « si la demande contient… va à… lis… skill… », les règles communes, le nommage, le format des tâches |
| 2. Identité | `Profil.md` | à chaque conversation | votre prénom, votre ville, votre fuseau horaire, vos préférences, votre niveau avec les agents |
| 3. Règles du dossier | `<Dossier>/CONTEXT.md` | quand il entre dans ce dossier | format des fichiers du dossier, étapes à suivre, cas où il doit demander |
| 4. Savoir-faire | `.claude/skills/<nom>/SKILL.md` | quand la demande correspond (« mon brief », « ajoute au wiki ») | une procédure en étapes, qui touche plusieurs dossiers |
| 5. Données | les autres fichiers | seulement ceux qu'il faut | vos rendez-vous, contacts, séances, notes… |

Pourquoi des couches : moins l'agent lit, moins il se trompe, et plus il répond vite.
Une règle écrite au bon endroit est relue à chaque fois ; une consigne donnée en conversation est oubliée à la suivante.

## Le trajet d'une demande

Exemple : « Déjeuner avec Léa Fontaine jeudi à 12 h 30, on s'est rencontrés au salon. »

1. **Vous parlez.** Au clavier, ou à la voix (la dictée du téléphone transforme la voix en texte).
2. **L'agent lit la carte.** `AGENTS.md` dit : un rendez-vous va dans `Agenda/`, une personne dans `Contacts/`, un événement dans `Journal/`.
3. **Il lit votre profil, puis les règles de chaque dossier touché.** `Agenda/CONTEXT.md` : convertir « jeudi » en date exacte dans votre fuseau horaire, une ligne par rendez-vous. `Contacts/CONTEXT.md` : chercher si Léa existe déjà avant de créer une fiche.
4. **Il écrit.** Une ligne dans `Agenda/agenda.md`, une fiche `Contacts/lea-fontaine.md`, une entrée dans `Journal/quotidien/`.
5. **Il enregistre dans GitHub**, sur `main` (commit, pull, push). Sans cette étape, rien n'est gardé (voir « Où vivent les données »).
6. **Il répond en une ligne par fichier** : `fichier → ce qui a été écrit`.

S'il manque une information ou s'il y a un doute (deux contacts « Léa »), il demande avant d'écrire.

## Les dossiers

### `Agenda/`

| Fichier | Contenu |
|---|---|
| `CONTEXT.md` | règles : dates relatives converties, réponse à « qu'est-ce que j'ai cette semaine » |
| `agenda.md` | une ligne par rendez-vous, triées par date : `- AAAA-MM-JJ HH:MM — description (lieu)` |

Lu par le brief du matin. Si un agenda en ligne est branché (voir « Connecteurs »), `agenda.md` reste la copie de référence.

### `Contacts/`

| Fichier | Contenu |
|---|---|
| `CONTEXT.md` | règles : chercher avant de créer, demander si prénom ambigu, n'écrire que ce qui a été dit |
| `_modele.md` | le modèle d'une fiche |
| `prenom-nom.md` | une fiche par personne ; le bas est un historique daté qu'on complète sans effacer |

### `Journal/`

| Fichier | Contenu |
|---|---|
| `CONTEXT.md` | règles : réécrire proprement en gardant vos mots, thèmes, symboles des rêves |
| `quotidien/AAAA-MM-JJ.md` | le journal du jour ; plusieurs entrées s'ajoutent avec l'heure |
| `reves/AAAA-MM-JJ-reve.md` | un rêve par fichier |

### `Sport/`

| Fichier | Contenu |
|---|---|
| `CONTEXT.md` | règles : notation (`60 kg 8/8/7`, `PDC`), étapes pour enregistrer une séance, records |
| `index.md` | le résumé : dernière séance et meilleure performance par exercice. L'agent le lit d'abord |
| `seances/AAAA-MM-JJ-seance.md` | une fiche par séance |
| `exercices/nom-exercice.md` | une fiche par exercice : tableau `date, variante, séries, poids, notes` |

Les mêmes données sont vues deux fois (par séance, par exercice) pour répondre vite à « où j'en suis au développé couché ».

### `Budget/`

Le budget se fait sans code : l'agent lit le relevé exporté de votre banque et fait le bilan du mois.

| Fichier | Contenu |
|---|---|
| `CONTEXT.md` | règles : lire le relevé, classer, faire le bilan, vérifier les totaux, garde-fous |
| `categories.md` | vos catégories (6 à 10), avec des exemples de commerçants ; rempli à la première utilisation |
| `objectifs.md` | le plafond par catégorie et l'épargne visée chaque mois |
| `marchands.md` | « libellé du relevé → catégorie », appris au fil des mois |
| `A_traiter/` | vous y déposez l'export de la banque (CSV, ou PDF à défaut) |
| `Traites/` | le relevé, une fois traité |
| `Bilans/AAAA-MM.md` | le bilan du mois : réel ou objectif par catégorie, écarts, questions |

Comment une transaction est classée, dans l'ordre : d'abord `marchands.md` ; sinon l'agent propose une catégorie d'après le libellé ; s'il doute, il vous demande, puis ajoute la réponse à `marchands.md`.
Le système apprend donc vos commerçants, et vous pose de moins en moins de questions.

Garde-fous : aucun chiffre inventé. Le total du bilan doit être égal au total du relevé, sinon l'agent le signale. Jamais de conseil fiscal ni de placement.

### `Objectifs/`

| Fichier | Contenu |
|---|---|
| `CONTEXT.md` | règles : une tâche faite est cochée, ménage le dimanche, objectif de la semaine relié au long terme |
| `objectifs.md` | objectifs de la semaine, puis à long terme |
| `todo.md` | les tâches, en cases à cocher (`- [ ]`, `- [x]`) |

### `Wiki/`

| Fichier | Contenu |
|---|---|
| `CONTEXT.md` | règles : pas d'affirmation sans source, comment répondre à « que sais-je sur X » |
| `sources/AAAA-MM-JJ-sujet.md` | une source (vidéo, article, notes) et son résumé ; on n'y touche plus |
| `pages/sujet.md` | une page par sujet, qui rassemble ce qu'on sait, avec ses sources |
| `index.md` | la liste des pages, une ligne chacune |
| `ajouts.md` | ce qui a été ajouté et quand ; lu par le brief du matin |

### Vidéos YouTube : Supadata (facultatif)

YouTube bloque souvent les ordinateurs du cloud. Le skill `ingerer-source` récupère donc le texte d'une vidéo par l'API de Supadata (`api.supadata.ai`).
La clé n'est jamais écrite dans le dépôt : elle est enregistrée comme secret réseau de l'environnement Claude Code (hôte `api.supadata.ai`, en-tête `x-api-key`), et ajoutée aux requêtes au passage. L'agent envoie la valeur `proxy-injected` à la place.
Sans clé, l'agent demande de coller le texte de la vidéo. Mise en place : `INSTALLATION.md`, étape 9.

### `.claude/`

| Fichier | Contenu |
|---|---|
| `skills/premier-demarrage/SKILL.md` | la configuration de départ, en mode guidé (débutant) ou rapide (habitué) : profil, domaines, budget, brief, première commande |
| `skills/brief-du-matin/SKILL.md` | lit l'agenda, les objectifs, la to-do, le journal d'hier, le dernier bilan, le wiki récent, et écrit un brief court |
| `skills/ingerer-source/SKILL.md` | récupère une source (page, texte, vidéo YouTube via Supadata), la résume, met à jour les pages du wiki |
| `skills/nouvelle-fonction/SKILL.md` | ajoute ou modifie une fonction avec la personne : besoin, choix de la forme (domaine, procédure, règle), plan validé, construction, essai, un seul commit |

## Où vivent les données

Avec Claude Code sur le web ou le téléphone, chaque conversation tourne dans un ordinateur temporaire, dans le cloud.
Au début, il copie votre dépôt GitHub. À la fin, cet ordinateur est effacé.

Conséquence : **ce que l'agent écrit n'est gardé que s'il l'enregistre dans GitHub**.
La carte `AGENTS.md` fixe la règle : une seule branche, `main` ; au début de chaque conversation, `git pull --rebase` ; après chaque modification, commit, `git pull --rebase`, puis push. Jamais d'autre branche ni de pull request : une conversation suivante, qui part de `main`, ne verrait pas les changements.

Avantages :
- **Un historique de tout.** GitHub garde chaque version de chaque fichier. Une erreur de l'agent se répare.
- **Partout pareil.** Le téléphone et l'ordinateur voient les mêmes fichiers.
- **Privé.** Le dépôt est privé : vous seul y avez accès.

Ce que ça demande : ne rien déposer de sensible que vous ne voulez pas chez GitHub (numéros de carte, mots de passe). Un relevé bancaire y sera stocké ; c'est à vous de juger.

## Ce qui tourne tout seul

- **Le brief du matin (recommandé au démarrage).** Une tâche planifiée ouvre une conversation chaque matin avec « Prépare mon brief du matin. » ; l'agent suit `brief-du-matin` et vous lisez le résultat dans l'appli. L'agent peut créer la tâche lui-même, après votre « oui ».
- **Rien d'autre.** L'agent n'agit que quand vous lui parlez, ou quand une tâche planifiée le lance.

## Connecteurs (facultatif)

Claude Code peut se brancher sur un agenda ou une messagerie en ligne (claude.ai/customize/connectors, puis une nouvelle conversation). Le premier démarrage le propose. L'agent peut alors lire vos vrais rendez-vous ou préparer un message.
Règle à garder dans `AGENTS.md` : **aucune action vers l'extérieur sans votre confirmation** (envoyer un message, accepter une invitation, créer un événement partagé).
Le système marche sans connecteur.

## Changer d'agent

Rien dans les dossiers n'est propre à Claude. Ce sont des fichiers texte avec des règles écrites en français. Le nommage et le format des tâches sont dans `AGENTS.md` lui-même, pour qu'un autre agent les ait sans chargement spécial.

| Pièce | Propre à Claude Code ? | Avec un autre agent |
|---|---|---|
| `AGENTS.md`, les `CONTEXT.md`, les données | non | `AGENTS.md` est un nom de fichier que plusieurs agents lisent d'eux-mêmes (par exemple Codex d'OpenAI) ; sinon, dites-lui « lis `AGENTS.md` d'abord » |
| `CLAUDE.md` | oui | inutile : il ne fait que charger `AGENTS.md` et `Profil.md` ; dites à l'autre agent de lire ces deux fichiers |
| `.claude/skills/` | déclenchement automatique propre à Claude Code | ce sont des procédures en texte : « suis `.claude/skills/brief-du-matin/SKILL.md` » |
| tâche planifiée, voix, connecteurs | fonctions de l'appli | à refaire avec les outils de l'autre agent |
| clé Supadata | injectée par l'environnement Claude Code | mettez la clé dans la variable `SUPADATA_API_KEY` ; le skill l'utilise si elle existe |

Gardez la structure des dossiers et les fichiers : ils sont le système. L'agent est l'outil qui les lit.
Ce passage n'a pas été testé avec un autre agent que Claude Code.

## Ajouter un domaine

1. Créez un dossier (`Lectures/`, `Voyages/`…).
2. Écrivez son `CONTEXT.md` : à quoi il sert, le format des fichiers, les étapes, les cas où l'agent doit demander. Gardez-le court.
3. Ajoutez une ligne dans les deux tables de `AGENTS.md` (« Où vivent les choses » et « Route selon la demande »), et le nom du domaine dans `Profil.md`.
4. Si le brief du matin doit en parler, ajoutez le fichier à lire dans `.claude/skills/brief-du-matin/SKILL.md`.

Ou demandez-le à l'agent : « Je voudrais suivre mes lectures. » Il suit `.claude/skills/nouvelle-fonction/SKILL.md` : il pose les questions utiles, choisit la forme la plus simple (un domaine, une procédure, ou une règle dans un domaine existant), montre le plan, attend votre feu vert, construit, essaie avec vous, et enregistre en un seul commit. Il ne modifie jamais la structure en passant : c'est ce qui garde le système lisible.

## Les principes

- **Un dossier, une tâche.** Chaque dossier a ses règles et ne dépend pas des autres.
- **La règle est écrite, pas dite.** Ce qui doit durer va dans un `CONTEXT.md`.
- **Lire le moins possible.** La carte, puis le dossier utile, puis les fichiers utiles.
- **Ne rien inventer.** Une information manque : l'agent demande.
- **Tout est lisible.** Vous pouvez ouvrir n'importe quel fichier et corriger l'agent à la main.
