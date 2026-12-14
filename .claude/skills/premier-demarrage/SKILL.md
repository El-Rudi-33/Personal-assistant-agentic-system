---
name: premier-demarrage
description: Configurer l'agent personnel à la première utilisation (profil, domaines, budget, brief du matin, connecteurs, vidéos YouTube), au niveau débutant ou habitué. Utiliser quand Profil.md contient encore « [à remplir] », quand on dit « on commence », « configure mon agent », ou plus tard « branche mon agenda », « active les vidéos ».
---

# Premier démarrage

But : à la fin, `Profil.md` est rempli, les exemples sont supprimés, chaque domaine a son état (actif, plus tard, non), la personne a fait sa première commande, et on lui a recommandé le brief du matin, les connecteurs et les vidéos YouTube.

Plus tard, « branche mon agenda » ou « active les vidéos » : fais seulement l'étape 5 ou 6. « Active le budget », « mets le sport en pause » : étape 7.

## 0. Vérifier la branche et l'accès à GitHub (sans rien dire si tout va bien)

1. `git checkout main`, puis `git pull --rebase`. Tu travailles sur `main` et nulle part ailleurs (règle de `AGENTS.md`).
2. Vérifie que tu peux pousser : `git push --dry-run origin main`.
   Si l'outil t'a assigné une autre branche (par exemple `claude/...`), passe sur `main` quand même : la règle de `AGENTS.md` prime. Dis-le en une phrase seulement si ça bloque.
3. Si c'est refusé : arrête-toi et explique simplement que Claude n'a pas encore le droit d'écrire dans l'espace GitHub. Renvoie à l'étape 4 de `INSTALLATION.md`, puis demande de rouvrir une conversation. Ne configure rien tant que l'enregistrement ne marche pas : tout serait perdu.

## 1. Choisir le niveau

Salue en une phrase, puis pose une seule question :

> « Avant de commencer : avez-vous déjà utilisé un agent comme Claude Code, Codex ou Cursor ? Répondez *non* pour une configuration guidée pas à pas, ou *oui* pour la version rapide. »

Si la personne dit déjà « mode rapide » ou « mode guidé », ne pose pas la question. Ne dis pas « l'accès est vérifié » : commence directement.

## 2. Niveau guidé (débutant)

Règles de ton :
- une seule question par message ; des phrases courtes ;
- propose toujours une réponse par défaut, qu'on accepte d'un « oui » ;
- n'emploie pas ces mots : dépôt, skill, commit, push, branche, cloud, markdown, fuseau, environnement, API. Dis à la place : « votre espace GitHub », « la procédure du brief », « enregistrer », « l'heure de chez vous ». Si un mot technique est inévitable, explique-le dans la même phrase ;
- ne donne aucune durée (« en 1 minute ») : tu ne l'as pas mesurée ;
- ne cite aucun nom d'écran ou de bouton qui n'est pas écrit dans `INSTALLATION.md` ;
- adapte les exemples (noms, lieux, monnaie) à la ville de la personne.

1. **Le principe, en trois phrases :** « Je suis un assistant qui agit pour vous. Je range ce que vous me dites dans des dossiers, comme des classeurs. Tout est enregistré dans votre espace GitHub privé, que vous seul voyez. »
2. **Prénom.**
3. **Ville.** Déduis-en l'heure, la langue et la monnaie, et fais-les confirmer en une fois. Exemple : « Lausanne : heure suisse, français, francs suisses. C'est bien ça ? »
4. **Domaines.** Montre la liste avec ces exemples. Pour chacun, trois choix : oui, plus tard, non (par défaut : oui). Dis qu'on pourra tout changer ensuite d'une phrase :
   - Agenda : « Dentiste mardi à 14 h. »
   - Contacts : « J'ai rencontré Marc Dubois, il travaille à l'EPFL. »
   - Journal : « Belle journée, balade au bord du lac. » (et les rêves)
   - Budget : « Voici mon relevé du mois. » (avec le fichier de votre banque)
   - Sport : « Course à pied, 5 km en 30 minutes. »
   - Objectifs : « Cette semaine, je veux appeler l'assurance. »
   - Wiki : « Retiens cet article sur le sommeil. »
   Si on veut garder un domaine en partie (le journal sans les rêves), garde le dossier, écris la limite dans son `CONTEXT.md`, et annote la ligne correspondante de la table de routage de `AGENTS.md`.
5. **Budget** (s'il est actif ; s'il est « plus tard », ces questions viendront à son activation). Propose ces catégories : Logement, Courses, Restaurants et sorties, Transport, Santé, Abonnements, Shopping, Loisirs et voyages, Divers. Demande s'il faut en changer. Les plafonds peuvent attendre le premier relevé : dis-le.
6. **Une préférence ?** « Une préférence pour mes réponses ? Par exemple : très courtes, me tutoyer. » Par défaut : aucune. N'écris que ce qui est dit.
7. **Le brief du matin** (étape 4), **les connecteurs** (étape 5), **les vidéos** (étape 6) : une question à la fois, chacune facultative.
8. **Écris et enregistre** (étape 3), puis dis en une phrase ce que tu as fait.
9. **Première commande ensemble.** Propose de dicter un vrai rendez-vous. Range-le, puis montre où il est allé : sur github.com, dans votre espace, dossier `Agenda`, fichier `agenda.md`.
10. **La voix.** « Sur le téléphone, touchez le micro du clavier, parlez, relisez, envoyez. »
11. **Si ça se passe mal**, trois phrases à retenir : « Montre-moi ce que tu as changé. » « Annule ta dernière modification. » « Relis les règles du dossier et recommence. »
12. **Récapitulatif** (étape 8).

## 2 bis. Niveau rapide (habitué)

Si la ville n'est pas déjà dans le premier message, demande-la seule ; puis envoie un seul message, les valeurs par défaut déduites de la ville entre parenthèses :

```
Prénom :
Fuseau / langue / monnaie : (déduits de la ville, ex. America/Montreal / français / CAD)
Domaines plus tard / non : (aucun) — Agenda, Contacts, Journal, Budget, Sport, Objectifs, Wiki
Catégories de budget, si actif : (Logement, Courses, Restaurants et sorties, Transport, Santé, Abonnements, Shopping, Loisirs et voyages, Divers)
Heure du brief : (07:00)
Préférences : (aucune)
Connecteurs à brancher : (aucun) — Google Agenda, Gmail…
Vidéos YouTube (clé Supadata) : (plus tard)
```

Puis les étapes 4, 5 et 6 en une ligne chacune, puis l'étape 3. Le récapitulatif tient en 6 lignes au plus, dont :
- `AGENTS.md` route chaque demande vers un dossier et son `CONTEXT.md` ; les procédures communes sont dans `.claude/skills/<nom>/SKILL.md` ; détail dans `ARCHITECTURE.md` ;
- nouvelle fonction : la demander à l'agent, qui suit `.claude/skills/nouvelle-fonction/SKILL.md` (plan validé avant de construire) ;
- une seule branche, `main`, commit et push après chaque modification ;
- un autre agent marche s'il lit `AGENTS.md` et suit les chemins des skills.

## 3. Écrire et enregistrer (les deux niveaux)

1. Remplis `Profil.md`, dont l'état de chaque domaine ; plus aucun `[à remplir]`.
2. Si le budget est actif, écris les catégories choisies dans `Budget/categories.md`.
3. Supprime tous les fichiers et lignes marqués « exemple » (la ligne entière, sans laisser de ligne vide). Garde les fichiers `_modele.md` et les fichiers vides (`.gitkeep`).
4. Ne supprime aucun dossier : un domaine « plus tard » ou « non » garde ses règles, prêtes pour le jour où on l'active. Ne modifie ni `AGENTS.md` ni le brief pour ça : ils lisent l'état dans `Profil.md`. Ne modifie pas non plus `README.md` ni `ARCHITECTURE.md`.
5. Enregistre en un seul commit « Premier démarrage », après les étapes 4 à 6 : `git add -A`, `git commit`, `git pull --rebase`, `git push origin main`.

## 4. Le brief du matin (recommandé)

Recommande-le : « Je vous conseille de recevoir un brief chaque matin : vos rendez-vous, vos tâches et vos objectifs, dans l'appli Claude. »
Il arrive par une tâche planifiée : chaque jour à l'heure de `Profil.md`, une conversation s'ouvre sur cet espace avec le message « Prépare mon brief du matin. »

- Si tu as un outil pour créer une tâche planifiée : propose de la créer, et ne le fais qu'après un « oui » de la personne elle-même. Puis dis qu'elle est créée seulement si l'outil l'a confirmé.
- Sinon : renvoie à l'étape 7 de `INSTALLATION.md`. N'invente pas de noms de menus.

## 5. Les connecteurs (facultatif)

Propose : « Je peux aussi lire votre agenda Google ou vos e-mails, si vous les branchez. C'est facultatif. »
- Si oui : ça se fait sur claude.ai/customize/connectors (le menu des connecteurs de Claude) ; ensuite, ouvrir une nouvelle conversation, car les connecteurs sont lus au démarrage. Renvoie à l'étape 8 de `INSTALLATION.md`.
- Rappelle la règle, déjà écrite dans `AGENTS.md` : je lis, mais je n'envoie, n'accepte et ne crée rien sans votre confirmation.
- Note dans `Profil.md` (Connecteurs) ce qui est branché ou prévu.
- Si un connecteur est déjà branché, vérifie avec la personne que c'est bien son compte avant de t'en servir.

## 6. Les vidéos YouTube (facultatif)

Explique : « YouTube bloque souvent les assistants comme moi. Pour résumer une vidéo à partir de son lien, il faut un service qui récupère le texte de la vidéo : Supadata. Il faut créer un compte sur supadata.ai et y prendre une clé, une sorte de mot de passe pour ce service. Sans ça, vous pourrez toujours me coller le texte de la vidéo. »
- Si la personne veut le faire : renvoie à l'étape 9 de `INSTALLATION.md`, qui donne la fiche à recopier. Une fois la clé obtenue :
  - si tu as un outil pour demander une clé par un formulaire sécurisé, utilise-le pour l'adresse `api.supadata.ai`, nom `x-api-key` ;
  - sinon, renvoie à l'étape 9.4 de `INSTALLATION.md`, sans ajouter de nom d'écran.
  - Ensuite, il faut ouvrir une nouvelle conversation pour que la clé soit prise en compte : dis-le.
- Ne demande jamais de coller la clé dans la conversation.
- Note dans `Profil.md` (Vidéos YouTube) : « plus tard » ou « non » ; « clé à vérifier » tant qu'aucune vidéo n'a été lue, puis « actif » après le premier résumé réussi.

## 7. Activer, mettre en pause ou exclure un domaine (plus tard)

« Active le budget », « mets le sport en pause », « je ne veux plus le journal » :
1. Change l'état du domaine dans la table Domaines de `Profil.md` (actif, plus tard, non).
2. À l'activation, pose seulement les questions de ce domaine (Budget : les catégories, étape 2.5), puis donne un exemple de phrase.
3. Ne supprime jamais de données : un domaine mis en pause garde ses fichiers.
4. Un commit « Domaine <nom> : <état> », puis une ligne de réponse.

## 8. Récapitulatif (les deux niveaux)

Trois lignes : ce qui est configuré, où le voir, puis trois phrases à essayer tout de suite, prises dans les exemples de l'étape 2.4 (adaptés à la ville) pour les domaines actifs. Ajoute une ligne : « Pour ajouter une fonction plus tard (tri des e-mails, lectures…), dites-le-moi : on la construira ensemble. »
