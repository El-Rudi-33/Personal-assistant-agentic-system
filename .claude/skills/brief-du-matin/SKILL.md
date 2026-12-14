---
name: brief-du-matin
description: Préparer le brief du matin à partir de l'agenda, des objectifs, de la to-do, du journal, du budget et du wiki. Utiliser quand on demande « mon brief », « prépare mon brief du matin », ou depuis une tâche planifiée chaque matin.
---

# Brief du matin

Date du jour : celle du fuseau de `Profil.md` (`TZ=<fuseau> date`), pas celle de la machine. Relis les fichiers à chaque fois, même si tu crois les connaître.

Lis, dans cet ordre, et seulement ces fichiers (saute ceux des domaines qui ne sont pas « actif » dans `Profil.md`) :
1. `Agenda/agenda.md` : les rendez-vous d'aujourd'hui, et ceux des 7 prochains jours
2. `Objectifs/objectifs.md` et `Objectifs/todo.md` : objectifs de la semaine, tâches non cochées
3. Le dernier fichier de `Journal/quotidien/` : ce qui s'est passé hier
4. Le dernier fichier de `Budget/Bilans/`, seulement s'il date du mois en cours ou du mois dernier
5. Les 5 dernières lignes de `Wiki/ajouts.md` : ce qui a été appris récemment

Écris un brief court, lisible sur téléphone :

```
Aujourd'hui : <rendez-vous, avec l'heure>
Cette semaine : <les rendez-vous des 7 prochains jours, avec le jour>
Priorités : <3 tâches au plus, les plus importantes>
Objectif de la semaine : <où on en est>
Hier : <une phrase>
Budget : <une phrase sur le dernier bilan, ou « pas de bilan récent »>
Appris récemment : <1 ou 2 sujets du wiki>
```

N'invente rien : une section sans donnée s'écrit « rien ». Un domaine qui n'est pas « actif » dans `Profil.md` n'a pas de ligne dans le brief. Le brief ne modifie aucun fichier.
