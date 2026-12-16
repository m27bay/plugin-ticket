---
name: next
description: Propose le prochain ticket à traiter depuis le backlog du GitHub Project du repo, trié par priorité, sans rien modifier. À utiliser pour « quel ticket je prends ? », « prochain ticket », « qu'est-ce qu'il reste dans le backlog ».
allowed-tools: Read, Bash(gh repo view:*), Bash(gh project field-list:*), Bash(gh project item-list:*), Bash(gh issue view:*)
model: haiku
context: fork
agent: Explore
---

# Prochain ticket

Ce skill est en lecture seule : il ne modifie ni les issues ni le Project.

1. Trouve le Project du repo et liste ses éléments, avec les procédures A et E du skill `project` (si tu ne peux pas l'invoquer, lis `${CLAUDE_SKILL_DIR}/../project/SKILL.md`). Si aucun Project n'est lié au repo, dis-le et arrête-toi.
2. Ne garde que les éléments qui remplissent toutes ces conditions :
   - `content.type` vaut `Issue` ;
   - `content.repository` est le repo courant ;
   - le statut est `Backlog`, `Todo`, `Ready` ou vide, sans tenir compte de la casse.
3. Écarte les tickets bloqués. Cherche dans le corps les mentions « Bloqué par #N », « Blocked by #N » ou « Depends on #N ». Pour chaque N trouvé, lance `gh issue view N --json state`. Si l'une de ces issues est encore `OPEN`, le ticket est bloqué.
4. Trie les tickets restants :
   1. par priorité, de P0 à P2, les tickets sans priorité en dernier ;
   2. puis par taille, du plus petit au plus grand (XS < S < M < L < XL), les tickets sans taille en dernier ;
   3. puis par numéro croissant.
5. Affiche au plus 5 tickets sous forme de tableau : `# | Titre | Priority | Size | autres champs utiles (ex. Lot)`. Indique combien de tickets sont bloqués, avec les issues qui les bloquent.
6. Recommande le premier ticket en une phrase, puis propose `/ticket:triage <n°>`.
