# Sport

Suivi des séances et de la progression. Deux vues des mêmes données :
une fiche par séance (`seances/`), une fiche par exercice (`exercices/`). `index.md` résume tout : lis-le d'abord.

## Format

- Séance : `seances/AAAA-MM-JJ-seance.md` (liste des exercices faits ce jour-là).
- Exercice : `exercices/nom-exercice.md`, un tableau `date | variante | séries | poids | notes`, du plus ancien au plus récent.
- Poids en kg ; poids du corps = `PDC`, lesté = `PDC+10`. Répétitions par série séparées par `/` : `8/8/7`.

## Enregistrer une séance

1. Crée la fiche de séance.
2. Ajoute une ligne dans chaque fiche d'exercice (crée-la si nouvel exercice).
3. Mets à jour `index.md` (dernière séance, meilleure performance).
4. Compare à la séance précédente du même exercice : signale un record et donne l'objectif de la prochaine fois.

Blessure ou douleur : fichier `AAAA-MM-JJ-blessure.md` à la racine de `Sport/`, avec un tableau de suivi.
Entrée ambiguë (poids manquant, exercice inconnu) : demande avant d'écrire.
