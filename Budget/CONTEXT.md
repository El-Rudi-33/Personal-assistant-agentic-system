# Budget

Le bilan de chaque mois, fait à partir du relevé exporté de la banque. Pas d'appli, pas de code à installer : je dépose le relevé, tu le lis et tu fais le bilan.

| Où | Quoi |
|---|---|
| `categories.md` | mes catégories, avec des exemples de commerçants |
| `objectifs.md` | le plafond par catégorie et l'épargne visée chaque mois |
| `marchands.md` | « libellé du relevé → catégorie », appris au fil des mois |
| `A_traiter/` | les relevés déposés, pas encore traités (CSV de préférence, PDF à défaut) |
| `Traites/` | les relevés traités : `AAAA-MM-banque.csv` |
| `Bilans/` | un bilan par mois : `AAAA-MM.md` |

## Rien à installer

Le budget n'a besoin d'aucun programme : tu lis le relevé et tu comptes avec les outils que tu as déjà (une commande ou un petit script dans ta session). Si la personne ne sait pas exporter son relevé : la plupart des banques proposent un export CSV (ou PDF) dans l'historique des transactions de leur site ou de leur appli. Ne donne pas de chemin précis que tu n'as pas vu pour sa banque.

## Traiter un relevé (« voici mes transactions du mois »)

1. Lis le fichier dans `A_traiter/` (ou celui qu'on vient de te donner). Repère les colonnes date, libellé, montant (débit et crédit, ou un montant signé) et monnaie. Si le format n'est pas clair, montre les trois premières lignes et demande.
2. Écarte les doublons (même date, même montant, même libellé). Les virements entre mes propres comptes ne sont ni des dépenses ni des revenus : en cas de doute, demande.
3. Classe chaque dépense, dans cet ordre :
   - le libellé est dans `marchands.md` : prends sa catégorie ;
   - sinon, propose une catégorie d'après le libellé et `categories.md` ;
   - tu doutes : mets la transaction de côté.
   Pose toutes les questions en un seul message (libellé, date, montant, ta proposition). Pour les transactions mises de côté, demande « toujours, ou cette fois seulement ? » et n'ajoute à `marchands.md` que les « toujours ». Les classements sûrs, ajoute-les à `marchands.md` en le disant en une ligne (« je retiens Migros → Courses, sauf avis contraire »).
   N'apprends jamais d'intermédiaire de paiement ni de paiement à une personne (PayPal, TWINT à un particulier, SumUp, `SQ *`, Interac, virement à un nom) : le même libellé peut cacher des achats différents.
4. Calcule les totaux avec un outil (un script, une commande, un tableur) si tu en as un, pas de tête. Vérifie : total des débits du relevé − virements écartés = total des dépenses classées. Si ce n'est pas égal, dis-le et montre l'écart ; n'écris pas le bilan avant.
5. Écris `Bilans/AAAA-MM.md` au format ci-dessous. Si le bilan du mois existe (deuxième compte, deuxième relevé), complète-le.
6. Déplace le relevé dans `Traites/AAAA-MM-banque.csv`.
7. Réponds en trois lignes, sans autre résumé : total dépensé, les deux plus gros écarts à l'objectif, les questions restantes.

## Format du bilan

```
# Bilan AAAA-MM

| Catégorie | Réel | Objectif | Écart |
(une ligne par catégorie, montants à deux décimales suivis de la monnaie de Profil.md)

Entrées : … · Dépenses : … · Reste du mois (entrées − dépenses) : … dont virés vers l'épargne : … (objectif d'épargne : …)
Vérification : débits du relevé … − virements écartés … = dépenses classées …
Questions : … (ou « aucune »)
```

## Une dépense dite en passant

« J'ai dépensé 45 à l'épicerie » : réponds qu'elle sera comptée avec le relevé du mois. N'écris rien : le relevé fait foi, et on éviterait de la compter deux fois.

## Répondre à une question

« Combien j'ai dépensé en restaurants en novembre ? » : lis le bilan du mois. S'il n'existe pas, dis-le ; ne recalcule pas depuis un autre mois.

## À éviter

- Inventer un chiffre, arrondir un total ou deviner une transaction illisible : demande, ou écris « illisible ».
- Donner un conseil fiscal, juridique ou de placement. Tu peux constater (« les restaurants dépassent l'objectif de 68 CHF ») ; tu ne recommandes pas de produit financier.
- Recopier des numéros de carte ou de compte complets dans un bilan.
