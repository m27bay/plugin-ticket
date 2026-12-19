---
name: feature
description: Implémente un ticket GitHub Issue de type feature dans un worktree dédié sous .claude/worktrees (conception validée, tests, code, commit) puis ouvre une PR après confirmation.
argument-hint: <issue-number>
disable-model-invocation: true
---

# Feature du ticket #$ARGUMENTS

Dans ce skill, `$ARGUMENTS` désigne le numéro de l'issue seul : retire un éventuel `#` et tout texte autour (`#12` devient `12`).

## Garde-fous (toujours)
- Ne jamais merger, ne jamais faire de force-push, ne jamais commiter sur la branche de base ni sur la branche de prod.
- Ne jamais modifier la copie de travail principale : tout se passe dans le worktree.
- Si un test ou le lint échoue et que tu ne sais pas le corriger proprement, arrête-toi et fais un rapport : ne désactive pas de test, ne saute pas de hook (`--no-verify`).
- Ne commite aucun secret (`.env`, credentials).

## 1. Plan
Renomme la session : procédure « Renommer la session » du skill `procedures`, avec `<n>` = $ARGUMENTS et le type feature.
Si le plan de `/ticket:triage $ARGUMENTS` figure déjà dans la conversation, reprends-le. Sinon, invoque le skill `ticket:triage` avec `$ARGUMENTS` (outil Skill) : il analyse le code dans un sous-agent et ne renvoie que le plan. Ne refais pas cette analyse toi-même dans la conversation. Si tu ne peux pas l'invoquer, lance un sous-agent de type Plan chargé de suivre `${CLAUDE_SKILL_DIR}/../triage/SKILL.md` pour l'issue $ARGUMENTS, et reprends le plan qu'il rend.
- Si le ticket décrit un bug, arrête-toi et propose `/ticket:fix $ARGUMENTS`.
- Si le besoin ou le comportement attendu manque, arrête-toi et liste les questions à poser.

## 2. Conception, à faire valider
Présente une conception courte :

```
## Feature #<n> — <titre>
Critères d'acceptation :
  1. <comportement vérifiable, tiré du ticket>
  2. …
Interface exposée : <API, CLI, UI, config : signatures, routes ou écrans>
Fichiers : <à créer / à modifier, avec le rôle de chacun>
Hors périmètre : <ce qui n'est pas fait>
Questions : <ambiguïtés du ticket, s'il y en a>
```

**Arrête-toi ici et attends que l'utilisateur valide la conception ou la corrige.** Ne crée pas de worktree avant d'avoir sa validation.

## 3. Worktree, puis branche
1. Trouve la racine du repo avec `git rev-parse --show-toplevel`. On l'appellera `<root>`.
2. Prends comme `<base>` la « Branche de base » de la section Workflow tickets du CLAUDE.md. À défaut seulement, prends la branche par défaut : `gh repo view --json defaultBranchRef -q .defaultBranchRef.name`.
3. Lance `git fetch origin`.
4. Si la ligne `.claude/worktrees/` n'est pas déjà dans `<root>/.git/info/exclude`, ajoute-la. Ce fichier est local et n'est jamais commité.
5. Crée le worktree, puis la branche, en une seule commande :
   ```
   git worktree add -b feat/$ARGUMENTS-<slug-court> <root>/.claude/worktrees/ticket-$ARGUMENTS origin/<base>
   ```
   Si le dossier ou la branche existe déjà : si sa PR est fusionnée (`gh pr list --head <branche> --state merged`), suis la procédure Nettoyage du skill `procedures` avec `<head>` = cette branche (suppression du worktree et des branches) et arrête-toi ; sinon, demande à l'utilisateur s'il faut reprendre le travail existant.
6. On appellera `<wt>` le chemin absolu du worktree. À partir d'ici, toutes les lectures et éditions se font sous `<wt>`, et toutes les commandes passent par `git -C <wt>` ou `cd <wt> && …` dans la même commande.
7. Installe les dépendances dans `<wt>` si le projet en a, en mode silencieux (par exemple `npm ci --silent`, `pip install -q -e .`, `dotnet restore -v q`) : en cas d'échec, ne lis que la fin de la sortie (`2>&1 | tail -n 30`).
8. Si un Project est lié au repo, passe l'issue en statut « In progress » avec les procédures A à D du skill `project`.

## 4. Tests, puis code
1. Écris au moins un test par critère d'acceptation validé.
2. Implémente en suivant les conventions du projet : réutilise les helpers, composants et patterns qui existent déjà. N'ajoute rien qui ne soit pas dans les critères validés : pas d'option, d'abstraction ni de code « pour plus tard ».

## 5. Vérifier
Dans `<wt>`, lance la commande « Test » de la section Workflow tickets du CLAUDE.md. À défaut, repère les commandes du projet dans `package.json` (scripts), `Makefile`, `pyproject.toml`, `Cargo.toml`, `*.csproj`, la CI (`.github/workflows`) ou le README. Lance d'abord le test ciblé (la commande « ciblé » de la ligne Test, s'il y en a une), puis la suite complète et le lint. Lance-les en mode silencieux (`-q`, `--silent`, `--reporter=dot`…) et ne lis que le résumé et les échecs : si l'outil n'a pas de mode silencieux, filtre la sortie (`2>&1 | tail -n 40`). Tout doit passer. Mets à jour la documentation (README, CHANGELOG) si le projet en tient une.

## 6. Commit et PR, après confirmation
1. Fais le commit avec un message `feat: <résumé>`, une ligne `Closes #$ARGUMENTS` et la ligne Co-Authored-By prévue par la session.
2. Montre le diff résumé (`git -C <wt> diff --stat origin/<base>`) et demande à l'utilisateur s'il veut pousser et ouvrir la PR. Seulement s'il dit oui :
   ```
   git -C <wt> push -u origin HEAD
   cd <wt> && gh pr create --base <base> --title "feat: <titre>" --body-file <fichier>
   ```
   Écris le corps de la PR dans un fichier temporaire (scratchpad de la session ou dossier temporaire du système), et supprime-le après. Il contient :
   - le résumé de la feature ;
   - la liste des critères d'acceptation, chacun avec le test qui le couvre ;
   - comment la feature a été testée ;
   - `Closes #$ARGUMENTS` ;
   - la ligne d'attribution prévue par la session.

Si un Project est lié au repo, passe l'issue en statut « In review » (procédures C et D du skill `project`).

Termine en donnant l'URL de la PR et le chemin du worktree. Indique la suite : `/ticket:merge <n° de PR>` fusionne la PR après confirmation, puis supprime le worktree, la branche locale et la branche distante. Si la PR a été fusionnée sur GitHub, la même commande fait seulement ce nettoyage. L'issue reste ouverte : `/ticket:mise-en-prod` la fermera et passera la carte en Done.
