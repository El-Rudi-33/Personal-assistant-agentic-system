---
name: nouvelle-fonction
description: Ajouter ou modifier une fonction de l'agent personnel avec la personne, selon la méthode ICM (un dossier et ses règles, une procédure, une ligne dans la carte). Utiliser quand on demande une nouvelle capacité ou un nouveau domaine (« je voudrais un tri de mes e-mails », « suis mes lectures », « prépare mes voyages »), ou qu'on veut changer le fonctionnement d'un domaine existant.
---

# Ajouter une fonction

Le système tient parce que chaque chose est à sa place : une carte (`AGENTS.md`), un dossier par domaine avec ses règles (`CONTEXT.md`), des procédures (`.claude/skills/<nom>/SKILL.md`). Une fonction ajoutée au hasard casse cet ordre. On la construit donc **avec** la personne, par étapes, et rien n'est créé avant qu'elle ait validé le plan.

Parle au niveau de `Profil.md` (débutant : une question à la fois, pas de mots techniques ; habitué : direct).

## 1. Comprendre le besoin

Une question à la fois, et seulement celles dont la réponse manque :
1. **Le résultat :** qu'est-ce que vous voulez obtenir, concrètement ? (« chaque matin, la liste des e-mails importants »)
2. **Le déclencheur :** vous me le demandez (quelle phrase ?), ou ça doit se faire tout seul, chaque jour ?
3. **La source :** d'où viennent les informations ? Vous me les dites, un fichier que vous déposez, une page web, ou un service à brancher (e-mails, agenda) ?
4. **La destination :** où le résultat doit-il aller ? Un fichier à garder, une réponse dans la conversation, le brief du matin ?
5. **Les limites :** qu'est-ce que je ne dois jamais faire ? (supprimer, envoyer, répondre à votre place…)

## 2. Choisir la forme

| Si le besoin… | Alors |
|---|---|
| garde des informations d'un nouveau type (lectures, voyages, plantes) | un **domaine** : un dossier `Nom/` et son `CONTEXT.md` |
| est une suite d'étapes, qui touche plusieurs dossiers ou un service extérieur (tri des e-mails, préparation d'un voyage) | une **procédure** : `.claude/skills/<nom>/SKILL.md` |
| est une variante d'un domaine existant (« note aussi mes blessures ») | une **règle** ajoutée au `CONTEXT.md` de ce domaine, rien d'autre |
| doit se faire tout seul à heure fixe | une **tâche planifiée** en plus (créée seulement après un « oui » de la personne) |
| a besoin d'un service extérieur | un **connecteur** (claude.ai/customize/connectors) ou une **clé** (secret de l'environnement) : c'est la personne qui le fait |

Souvent, c'est un domaine pour garder les données, plus une procédure pour le traitement.
Choisis la forme la plus simple qui marche. Pas de code, pas d'installation de programme, sauf si la personne le demande et comprend ce que ça implique.

## 3. Montrer le plan et attendre le feu vert

Écris un plan court, puis demande : « Je le construis comme ça ? »

```
Ce que ça fera : <une phrase>
Comment le déclencher : « <phrase exacte> » (ou : chaque jour à <heure>)
Fichiers créés : <liste exacte>
Fichiers modifiés : AGENTS.md (deux lignes), Profil.md (une ligne), <autres, s'il le faut>
Ce que je ne ferai jamais : <les limites>
À faire par vous : <connecteur, clé, rien>
Exemple : « <phrase> » → <résultat attendu>
```

Rien n'est créé avant un « oui ». Si la personne change d'avis, refais le plan.
Si la demande contredit une règle de `AGENTS.md` (par exemple envoyer sans confirmation), dis-le et propose une version qui la respecte.

## 4. Construire

N'écris que les fichiers du plan validé.

**Un domaine :** dossier `Nom/` (nom court, sans accent) et `Nom/CONTEXT.md`, 25 lignes au plus, sur ce modèle :

```
# Nom

<À quoi sert ce dossier, en une ou deux phrases.>

| Fichier | Contenu |
|---|---|
| `...` | ... |

## Format
<Le format exact d'une entrée, avec un exemple.>

## Étapes
<Ce que tu fais quand une demande arrive, numéroté.>

## À éviter
<Les erreurs qui coûtent, et les cas où tu dois demander.>
```

**Une procédure :** `.claude/skills/<nom>/SKILL.md`, avec en tête `name` et une `description` qui contient les phrases qui la déclenchent ; puis des étapes numérotées, les seuls fichiers à lire, les garde-fous, et le format de la réponse.

**Puis, dans les deux cas :**
- `AGENTS.md` : une ligne dans « Où vivent les choses » et une dans « Route selon la demande », avec le chemin de la procédure dans la colonne Skill ;
- `Profil.md` : le domaine dans « Domaines actifs », et le connecteur s'il y en a un ;
- `.claude/skills/brief-du-matin/SKILL.md` : seulement si la personne veut le voir dans son brief.

Ne touche à aucun autre fichier, et jamais aux données des autres domaines.

## 5. Essayer avec la personne

Fais tourner l'exemple du plan, avec ses vraies phrases ou des données marquées « exemple ».
Montre le résultat. Si ce n'est pas ce qu'elle voulait, corrige le `CONTEXT.md` ou la procédure, pas le résultat à la main. Supprime ensuite les données d'essai.

## 6. Enregistrer et résumer

Un seul commit « Nouvelle fonction : <nom> » (`git add -A`, `git commit`, `git pull --rebase`, `git push origin main`) : ainsi, « annule ta dernière modification » retire toute la fonction d'un coup.

Réponds en trois lignes : ce qui marche maintenant, la phrase pour le déclencher, ce qui reste à faire par la personne.

## Modifier une fonction existante

Même chemin, plus court : comprendre ce qui doit changer (étape 1), montrer la modification exacte du `CONTEXT.md` ou de la procédure (étape 3), l'appliquer, essayer, un commit « Modification : <nom> ».

## Exemple : le tri des e-mails

- **Besoin :** chaque matin, savoir quels e-mails demandent une réponse.
- **Forme :** une procédure `.claude/skills/tri-emails/SKILL.md`, et un dossier `Emails/` avec `CONTEXT.md` (les règles de tri : expéditeurs importants, mots qui signalent l'urgence) et `a-traiter.md` (la liste du jour).
- **À faire par la personne :** brancher sa messagerie (connecteur).
- **Limites, écrites dans `Emails/CONTEXT.md` :** lecture seule ; aucun envoi, aucune réponse, aucune suppression ; ranger ou étiqueter un e-mail seulement après confirmation.
- **Déclencheur :** « trie mes e-mails », et une ligne dans le brief du matin si la personne le veut.
