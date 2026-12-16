---
name: move
description: Déplace une issue dans une autre colonne (Status) du GitHub Project du repo. À utiliser pour « passe le #12 en Ready », « déplace le ticket en Backlog », « mets #5 dans Todo ».
allowed-tools: Read, Bash(gh repo view:*), Bash(gh project field-list:*), Bash(gh project item-add:*), Bash(gh project item-edit:*), Bash(gh issue view:*)
model: haiku
---

# Déplacer un ticket de colonne

Arguments : `<N> [colonne]`.

1. Lance `gh issue view <N> --json url,title,state`. Si l'issue est introuvable, dis-le et arrête-toi.
2. Trouve le Project du repo avec la procédure A du skill `project`. Si aucun Project n'est lié au repo, dis-le et arrête-toi.
3. Récupère les options du champ Status avec la procédure B. Si la colonne n'est pas donnée ou n'existe pas, montre les colonnes disponibles et demande laquelle utiliser.
4. Récupère l'élément de l'issue avec la procédure C (elle ajoute l'issue au Project si elle n'y est pas), puis change son Status avec la procédure D.
5. Rends : `#N <titre> → <colonne>`.

Ne ferme ni ne rouvre l'issue, même en la passant en Done : c'est le rôle de `mise-en-prod` (et de `merge` pour un hotfix).
