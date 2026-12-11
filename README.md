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

1. **Créez un compte** sur github.com (gratuit).
2. **Copiez ce gabarit chez vous.** Sur cette page GitHub, cliquez sur **Use this template**, puis **Create a new repository**. Donnez-lui un nom (par exemple `mon-agent`) et cochez **Private** : ce seront vos données personnelles. Cliquez sur **Create repository**.
3. **Ouvrez Claude Code** sur claude.ai/code (ordinateur ou téléphone). La première fois, il vous demande d'accéder à GitHub : acceptez, puis choisissez votre dépôt `mon-agent`.
4. **Écrivez :** « On commence. » L'agent vous pose quelques questions, une à la fois, et configure tout avec vous : votre prénom, votre ville, les domaines à garder, vos catégories de budget, l'heure du brief. Puis vous faites ensemble votre première commande.

### Vous connaissez déjà les agents

1. **Use this template** → dépôt **privé**.
2. Ouvrez-le dans Claude Code (web, appli ou terminal) et dites « On commence, mode rapide » : un seul message à remplir, puis l'agent configure.
3. Autre agent (Codex, Cursor…) : les règles sont dans `AGENTS.md`, que la plupart lisent d'eux-mêmes. `CLAUDE.md` ne fait qu'y renvoyer. Les skills de `.claude/skills/` sont des procédures en texte : dites à l'agent de les suivre. Ce cas n'a pas encore été testé.

Le fonctionnement complet (les couches, chaque dossier, le cloud, changer d'agent) est dans `ARCHITECTURE.md`.

## Ce que vous pouvez lui dire

- « Déjeuner avec Léa Fontaine jeudi à 12 h 30, on s'est rencontrés au salon. » → agenda, fiche contact, journal
- « Voici mes transactions du mois. » (avec le relevé CSV de votre banque) → bilan du mois
- « Développé couché, 60 kilos, 8-8-7. » → suivi sport
- « Ajoute cette vidéo à mon wiki : <lien> » → résumé rangé dans le wiki
- « Qu'est-ce que j'ai cette semaine ? » → rendez-vous et tâches
- « Cette nuit j'ai rêvé que… » → journal de rêves
- « Mon brief. » → le brief du jour

**À la voix :** sur le téléphone, appuyez sur le micro du clavier et parlez ; le texte s'écrit, vous relisez, vous envoyez.

**Le brief chaque matin :** une tâche planifiée dans Claude Code envoie chaque jour « Lance le skill brief-du-matin et donne-moi le brief. » L'agent vous montre comment la créer pendant le premier démarrage.

## Si ça se passe mal

- « Montre-moi ce que tu as changé. »
- « Annule ta dernière modification. » GitHub garde chaque version de chaque fichier : rien n'est perdu.
- « Relis les règles du dossier et recommence. »
- Une règle ne vous va pas : changez-la dans le `CONTEXT.md` du dossier (ou demandez-le à l'agent). Il suit ce qui est écrit.

## Bon à savoir

- Vos relevés et vos notes sont stockés dans votre dépôt GitHub privé. N'y mettez ni mot de passe ni numéro de carte complet.
- L'agent n'envoie rien vers l'extérieur (message, invitation) sans votre confirmation. C'est écrit dans `AGENTS.md`.
- Il ne donne pas de conseil fiscal ni de placement.

## L'adapter

- Un nouveau domaine (lectures, voyages…) : un dossier avec son `CONTEXT.md`, et une ligne dans la table de `AGENTS.md`. Ou dites : « Crée un domaine Lectures pour noter les livres que je lis. »
- Gardez chaque `CONTEXT.md` court : ce sont les consignes que l'agent relit à chaque fois.

## Structure

```
AGENTS.md            la carte : où va chaque demande, règles, nommage
CLAUDE.md            renvoie à AGENTS.md (pour Claude Code)
Profil.md            qui vous êtes, votre ville et fuseau, vos préférences
ARCHITECTURE.md      comment le système est construit
.claude/skills/      premier-demarrage, brief-du-matin, ingerer-source
Agenda/              agenda.md
Contacts/            une fiche par personne
Journal/             quotidien/, reves/
Budget/              categories, objectifs, marchands, A_traiter/, Traites/, Bilans/
Sport/               index.md, seances/, exercices/
Objectifs/           objectifs.md, todo.md
Wiki/                sources/, pages/, index.md, ajouts.md
```

Les données incluses sont des exemples fictifs ; le premier démarrage les supprime.

## Crédit

La méthode (une carte, puis un fichier de règles par dossier) vient de Jake Van Clief : *Interpretable Context Methodology: Folder Structure as Agentic Architecture* (Van Clief et McDermott, 2026), https://arxiv.org/abs/2603.16021.

Gabarit de Thomas Canellas.
