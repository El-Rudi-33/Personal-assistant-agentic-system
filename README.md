# Agent personnel

Un seul agent pour l'agenda, les contacts, le journal, le budget, le sport, les objectifs et un wiki personnel.
Vous lui parlez, au clavier ou à la voix. Il range chaque information dans le bon dossier, retrouve ce que vous demandez et prépare un brief chaque matin.

Pas d'appli : des dossiers de fichiers texte. Chaque dossier a une seule tâche et ses règles écrites dans son `CONTEXT.md`.
Une carte à l'entrée (`AGENTS.md`) dit à l'agent où aller pour chaque demande. Il ne lit que le dossier utile, donc il se trompe moins.
Et vous pouvez ouvrir n'importe quel dossier pour voir exactement ce qu'il sait.

## Ce qu'il faut

- Un compte GitHub (gratuit) : vos fichiers y sont gardés, dans un espace privé.
- Un abonnement Claude payant qui inclut Claude Code : c'est l'agent.
- Ce gabarit.

## Installer

### Vous n'avez jamais utilisé d'agent

Suivez **`INSTALLATION.md`**, étape par étape. Il commence par la liste de ce que vous seul pouvez faire. En résumé :

1. **Créez un compte GitHub** (gratuit).
2. **Copiez ce gabarit dans un dépôt privé** (`mon-agent`) avec le bouton **Use this template**.
3. **Prenez un abonnement Claude** qui inclut Claude Code.
4. **Branchez GitHub sur Claude Code** : reliez les deux comptes, puis donnez à Claude l'accès à `mon-agent`, et seulement à lui.
5. **Écrivez « On commence. »** L'agent vous pose quelques questions, une à la fois, et configure tout avec vous. Puis vous faites ensemble votre première commande.

### Vous connaissez déjà les agents

1. **Use this template** → dépôt **privé**.
2. Ouvrez-le dans Claude Code : sur claude.ai/code, ou en local (`git clone` puis `claude` dans le dossier). Dites « On commence, mode rapide » : un seul message à remplir (ville, domaines, catégories, heure du brief, connecteurs, vidéos), puis l'agent configure et enregistre en un commit.
3. L'agent travaille sur `main` uniquement et pousse après chaque modification (règle de `AGENTS.md`). En local, autorisez `git` pour ne pas valider chaque commit.
4. Autre agent (Codex, Cursor…) : les règles sont dans `AGENTS.md`, que la plupart lisent d'eux-mêmes. `CLAUDE.md` ne fait qu'y renvoyer. Les skills de `.claude/skills/` sont des procédures en texte : dites à l'agent de les suivre. Ce cas n'a pas encore été testé.

Le fonctionnement complet (les couches, chaque dossier, le cloud, changer d'agent) est dans `ARCHITECTURE.md`.

## Ce que vous pouvez lui dire

- « Déjeuner avec Léa Fontaine jeudi à 12 h 30, on s'est rencontrés au salon. » → agenda, fiche contact, journal
- « Voici mes transactions du mois. » (avec le relevé CSV de votre banque) → bilan du mois
- « Développé couché, 60 kilos, 8-8-7. » → suivi sport
- « Ajoute cette vidéo à mon wiki : <lien> » → résumé rangé dans le wiki (avec Supadata, ou en collant le texte de la vidéo)
- « Qu'est-ce que j'ai cette semaine ? » → rendez-vous et tâches
- « Cette nuit j'ai rêvé que… » → journal de rêves
- « Mon brief. » → le brief du jour

**À la voix :** sur le téléphone, appuyez sur le micro du clavier et parlez ; le texte s'écrit, vous relisez, vous envoyez.

**Le brief chaque matin (recommandé) :** une tâche planifiée ouvre chaque jour une conversation avec « Prépare mon brief du matin. » L'agent vous propose de la créer pendant le premier démarrage.

**Agenda et e-mails (facultatif) :** branchez-les sur claude.ai/customize/connectors. L'agent lit, mais n'envoie, n'accepte et ne crée rien sans votre confirmation.

**Vidéos YouTube :** YouTube bloque souvent les assistants qui tournent dans le cloud. Pour résumer une vidéo à partir de son lien, branchez Supadata (`INSTALLATION.md`, étape 9). Sinon, collez le texte de la vidéo.

## Si ça se passe mal

- « Montre-moi ce que tu as changé. »
- « Annule ta dernière modification. » GitHub garde chaque version de chaque fichier : rien n'est perdu.
- « Relis les règles du dossier et recommence. »
- Une règle ne vous va pas : changez-la dans le `CONTEXT.md` du dossier (ou demandez-le à l'agent). Il suit ce qui est écrit.

## Bon à savoir

- Vos relevés et vos notes sont stockés dans votre dépôt GitHub privé, avec tout leur historique : un fichier supprimé reste dans l'historique. N'y mettez ni mot de passe ni numéro de carte complet.
- L'agent n'envoie rien vers l'extérieur (message, invitation) sans votre confirmation. C'est écrit dans `AGENTS.md`.
- Il ne donne pas de conseil fiscal ni de placement.

## L'adapter

- Une nouvelle fonction (tri des e-mails, lectures, voyages…) : dites-le à l'agent, par exemple « Je voudrais un tri de mes e-mails chaque matin. » Il suit la procédure `nouvelle-fonction` : il vous pose quelques questions, vous montre un plan, attend votre feu vert, construit, essaie avec vous, puis enregistre le tout en une fois. Il ne change pas la structure sans ce chemin.
- Gardez chaque `CONTEXT.md` court : ce sont les consignes que l'agent relit à chaque fois.

## Structure

```
AGENTS.md            la carte : où va chaque demande, règles, nommage
CLAUDE.md            charge AGENTS.md et Profil.md (pour Claude Code)
Profil.md            qui vous êtes, votre ville et fuseau, vos préférences
INSTALLATION.md      l'installation pas à pas, pour débuter
ARCHITECTURE.md      comment le système est construit
.claude/skills/      premier-demarrage, brief-du-matin, ingerer-source, nouvelle-fonction
Agenda/              agenda.md
Contacts/            une fiche par personne
Journal/             quotidien/, reves/
Budget/              categories, objectifs, marchands, A_traiter/, Traites/, Bilans/
Sport/               index.md, seances/, exercices/
Objectifs/           objectifs.md, todo.md
Wiki/                sources/, pages/, index.md, ajouts.md
```

Ce README et `ARCHITECTURE.md` décrivent le gabarit complet, même si vous mettez des domaines en pause ou les excluez. Pour changer : « active le budget », « mets le sport en pause ». Les données incluses sont des exemples fictifs ; le premier démarrage les supprime.

## Crédit

La méthode (une carte, puis un fichier de règles par dossier) vient de Jake Van Clief : *Interpretable Context Methodology: Folder Structure as Agentic Architecture* (Van Clief et McDermott, 2026), https://arxiv.org/abs/2603.16021.

Gabarit de Thomas Canellas.
