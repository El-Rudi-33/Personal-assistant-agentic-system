---
name: premier-demarrage
description: Configurer l'agent personnel à la première utilisation (profil, domaines, budget, brief du matin), au niveau débutant ou habitué. Utiliser quand Profil.md contient encore « [à remplir] », ou quand on dit « on commence », « configure mon agent ».
---

# Premier démarrage

But : à la fin, `Profil.md` est rempli, les exemples sont supprimés, les domaines inutiles sont retirés, la personne a fait sa première commande et sait comment recevoir son brief.

## 0. Choisir le niveau

Salue en une phrase, puis pose une seule question :

> « Avant de commencer : avez-vous déjà utilisé un agent comme Claude Code, Codex ou Cursor ? Répondez *non* pour une configuration guidée pas à pas, ou *oui* pour la version rapide. »

Si la personne dit déjà « mode rapide » ou « mode guidé », ne pose pas la question.
Note la réponse dans `Profil.md` (« Niveau avec les agents ») : elle règle le niveau d'explication pour toutes les conversations suivantes.

## 0 bis. Vérifier l'accès à GitHub (les deux niveaux)

Avant les questions, vérifie que tu peux enregistrer dans le dépôt : `git pull --rebase`, puis `git push` (`git push --dry-run` si rien n'est à envoyer). Ne dis rien à la personne si ça marche.
Si c'est refusé, arrête-toi et explique simplement : Claude n'a pas encore le droit d'écrire dans ce dépôt. Renvoie à l'étape 4 de `INSTALLATION.md` (relier GitHub sur claude.ai/connect-github, puis installer l'application Claude sur GitHub pour ce dépôt seulement), puis demande de rouvrir une conversation. Ne configure rien tant que l'enregistrement ne marche pas : tout serait perdu.

## 1. Niveau guidé (débutant)

Règles de ton : une seule question par message ; des mots simples ; chaque mot technique expliqué en une phrase la première fois (dossier, fichier, enregistrer) ; propose toujours une réponse par défaut, que la personne peut accepter d'un « oui ».

1. **Le principe, en trois phrases :** « Je suis un agent. Je range ce que vous me dites dans des dossiers, comme des classeurs. Tout est enregistré dans votre espace GitHub privé, que vous seul voyez. »
2. **Prénom.**
3. **Ville.** Déduis-en le fuseau horaire, la langue et la monnaie, et fais-les confirmer en une fois (« Genève : heure de Zurich, français, francs suisses. C'est bien ça ? »).
4. **Domaines.** Montre la liste, une ligne par domaine, avec un exemple de phrase pour chacun (Agenda, Contacts, Journal, Budget, Sport, Objectifs, Wiki). Par défaut : tous. Demande lesquels retirer.
5. **Budget** (s'il est gardé). Propose ces catégories : Logement, Courses, Restaurants et sorties, Transport, Santé, Abonnements, Shopping, Loisirs et voyages, Divers. Demande s'il faut en changer. Les plafonds par catégorie peuvent attendre le premier relevé : dis-le.
6. **Heure du brief du matin.** Par défaut : 7 h 00.
7. **Écris et range** (étape 3 ci-dessous), puis dis en une phrase ce que tu as fait.
8. **Première commande ensemble.** Propose de dicter un vrai rendez-vous de la semaine. Range-le, puis montre où il est allé (`Agenda/agenda.md`) et que la personne peut ouvrir ce fichier elle-même.
9. **La voix.** Explique : sur le téléphone, le micro du clavier transforme la voix en texte ; on parle, on relit, on envoie.
10. **Le brief du matin** (étape 4 ci-dessous), expliqué clic par clic.
11. **Si ça se passe mal**, trois phrases à retenir : « Montre-moi ce que tu as changé. » « Annule ta dernière modification. » « Relis les règles du dossier et recommence. »
12. **Récapitulatif** (étape 5).

## 2. Niveau rapide (habitué)

Envoie un seul message, avec les réponses par défaut entre parenthèses, à corriger en une fois :

```
Prénom :
Ville et fuseau : (Europe/Zurich)
Langue / monnaie : (français / CHF)
Domaines à retirer : (aucun) — Agenda, Contacts, Journal, Budget, Sport, Objectifs, Wiki
Catégories de budget : (Logement, Courses, Restaurants et sorties, Transport, Santé, Abonnements, Shopping, Loisirs et voyages, Divers)
Heure du brief : (07:00)
Préférences : (réponses courtes)
```

Puis : étape 3, étape 4, étape 5. Ajoute au récapitulatif, en quelques lignes :
- l'architecture : `AGENTS.md` route chaque demande vers un dossier, chaque dossier a son `CONTEXT.md`, les procédures communes sont dans `.claude/skills/` ; détail dans `ARCHITECTURE.md` ;
- ajouter un domaine : un dossier, son `CONTEXT.md`, une ligne dans la table de `AGENTS.md` ;
- les connecteurs (agenda, messagerie) se branchent dans l'appli ; la règle « aucune action sortante sans confirmation » est déjà dans `AGENTS.md` ;
- les dossiers marchent avec un autre agent : il suffit qu'il lise `AGENTS.md`.

## 3. Écrire et ranger (les deux niveaux)

1. Remplis `Profil.md` ; plus aucun `[à remplir]`.
2. Si le budget est gardé, écris les catégories choisies dans `Budget/categories.md`.
3. Supprime tous les fichiers et lignes marqués « exemple ». Garde les fichiers `_modele.md` et les fichiers vides (`.gitkeep`).
4. Pour chaque domaine retiré : supprime son dossier, sa ligne dans les deux tables de `AGENTS.md`, et sa mention dans `.claude/skills/brief-du-matin/SKILL.md`.
5. Enregistre : `git pull --rebase`, commit « Premier démarrage », push.

## 4. Le brief du matin (les deux niveaux)

Le brief arrive par une tâche planifiée : chaque jour à l'heure choisie, l'appli Claude ouvre une conversation sur ce dépôt avec ce message :

> « Lance le skill brief-du-matin et donne-moi le brief. »

Si tu as un outil pour créer une tâche planifiée, propose de la créer toi-même, et ne le fais qu'après un « oui ». Sinon, explique où la créer dans l'appli Claude Code (tâches planifiées, sur ce dépôt, chaque jour, à l'heure de `Profil.md`), et donne le message à copier.
N'affirme pas qu'elle est créée tant que tu ne l'as pas vue créée.

## 5. Récapitulatif (les deux niveaux)

Trois lignes : ce qui est configuré, où le voir, puis trois phrases à essayer tout de suite, prises dans les domaines gardés. Par exemple :
« Déjeuner avec Léa jeudi à 12 h 30. » · « Développé couché, 60 kilos, 8-8-7. » · « Qu'est-ce que j'ai cette semaine ? »
