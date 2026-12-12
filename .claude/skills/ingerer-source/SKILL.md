---
name: ingerer-source
description: Ingérer une source (vidéo, article, notes) dans le wiki personnel. Utiliser quand on donne un lien ou un texte à « ajouter au wiki », ou qu'on dit « retiens ça ».
---

# Ingérer une source dans le wiki

1. Récupère le contenu :
   - texte collé ou page web : lis-le directement ;
   - vidéo YouTube : YouTube bloque les ordinateurs du cloud, donc passe par Supadata. Avec Claude Code, la vraie clé est ajoutée au passage par l'environnement : envoie la valeur `proxy-injected`. Avec un autre outil, la clé est dans la variable `SUPADATA_API_KEY` :
     ```
     KEY="${SUPADATA_API_KEY:-proxy-injected}"
     curl -sS "https://api.supadata.ai/v1/transcript?url=URL_DE_LA_VIDEO&text=true" -H "x-api-key: $KEY"
     curl -sS "https://api.supadata.ai/v1/youtube/video?id=ID_DE_LA_VIDEO" -H "x-api-key: $KEY"
     ```
     La première renvoie `content` (le texte) ; la seconde `title`, `uploadDate`, `channel.name`. Une longue vidéo peut renvoyer un `jobId` : interroge `https://api.supadata.ai/v1/transcript/<jobId>` jusqu'à ce que ce soit prêt.
   - Si Supadata refuse (pas de clé, clé fausse, quota dépassé) ou si tu ne peux rien lire : dis-le simplement, et propose deux solutions : coller le texte de la vidéo (sur YouTube, plus facile sur ordinateur : « … Plus », puis « Afficher la transcription »), ou activer les vidéos (`.claude/skills/premier-demarrage/SKILL.md`, étape 6). Si la clé vient d'être enregistrée, rappelle qu'il faut ouvrir une nouvelle conversation. N'invente jamais le contenu.
2. Écris `Wiki/sources/AAAA-MM-JJ-sujet.md` : titre, auteur, lien, date, puis un résumé factuel (ce que dit la source, pas ton avis).
3. Trouve dans `Wiki/index.md` les pages concernées. Complète-les, ou crée une page depuis `Wiki/pages/_modele.md`. Chaque ajout cite la source.
4. Mets à jour `Wiki/index.md` (une ligne par nouvelle page) et ajoute une ligne à `Wiki/ajouts.md`.
5. Réponds en trois lignes : ce que tu as retenu, les pages touchées, une question ouverte si la source en soulève une.
