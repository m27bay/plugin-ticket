---
name: fix
description: Corrige un ticket GitHub Issue dans un worktree dédié sous .claude/worktrees (branche, test, correctif, commit) puis ouvre une PR après confirmation.
argument-hint: <issue-number>
disable-model-invocation: true
---

# Correction du ticket #$ARGUMENTS

Dans ce skill, `$ARGUMENTS` désigne le numéro de l'issue seul : retire un éventuel `#` et tout texte autour (`#12` devient `12`).

## Garde-fous (toujours)
- Ne jamais merger, ne jamais faire de force-push, ne jamais commiter sur la branche de base ni sur la branche de prod.
- Ne jamais modifier la copie de travail principale : tout se passe dans le worktree.
- Si un test ou le lint échoue et que tu ne sais pas le corriger proprement, arrête-toi et fais un rapport : ne désactive pas de test, ne saute pas de hook (`--no-verify`).
- Ne commite aucun secret (`.env`, credentials).

## 1. Plan
Renomme la session : procédure « Renommer la session » du skill `procedures`, avec `<n>` = $ARGUMENTS et le type fix.
Si le plan de `/ticket:triage $ARGUMENTS` figure déjà dans la conversation, reprends-le. Sinon, invoque le skill `ticket:triage` avec `$ARGUMENTS` (outil Skill) : il analyse le code dans un sous-agent et ne renvoie que le plan. Ne refais pas cette analyse toi-même dans la conversation. Si tu ne peux pas l'invoquer, lance un sous-agent de type Plan chargé de suivre `${CLAUDE_SKILL_DIR}/../triage/SKILL.md` pour l'issue $ARGUMENTS, et reprends le plan qu'il rend. Si le ticket décrit une feature et non un bug, arrête-toi et propose `/ticket:feature $ARGUMENTS`. Si le ticket manque d'informations, arrête-toi et liste les questions à poser.

## 2. Worktree, puis branche
1. Va à la racine du repo : `git rev-parse --show-toplevel`. On l'appellera `<root>`.
2. Prends comme `<base>` la « Branche de base » de la section Workflow tickets du CLAUDE.md. À défaut seulement, prends la branche par défaut : `gh repo view --json defaultBranchRef -q .defaultBranchRef.name`.
3. Lance `git fetch origin`.
4. Si la ligne `.claude/worktrees/` n'est pas déjà dans `<root>/.git/info/exclude`, ajoute-la. Ce fichier est local et n'est jamais commité ; sans cette ligne, le worktree apparaîtrait dans `git status`.
5. Crée le worktree, puis la branche, en une seule commande :
   ```
   git worktree add -b fix/$ARGUMENTS-<slug-court> <root>/.claude/worktrees/ticket-$ARGUMENTS origin/<base>
   ```
   Si le dossier ou la branche existe déjà : si sa PR est fusionnée (`gh pr list --head <branche> --state merged`), suis la procédure Nettoyage du skill `procedures` avec `<head>` = cette branche (suppression du worktree et des branches) et arrête-toi ; sinon, demande à l'utilisateur s'il faut reprendre le travail existant.
6. On appellera `<wt>` le chemin absolu du worktree. À partir d'ici, toutes les lectures et éditions se font sous `<wt>`, et toutes les commandes passent par `git -C <wt>` ou `cd <wt> && …` dans la même commande.
7. Installe les dépendances dans `<wt>` si le projet en a, en mode silencieux (par exemple `npm ci --silent`, `pip install -q -e .`, `dotnet restore -v q`) : en cas d'échec, ne lis que la fin de la sortie (`2>&1 | tail -n 30`).
8. Si un Project est lié au repo, passe l'issue en statut « In progress » avec les procédures A à D du skill `project`.

## 3. Test, puis correctif
1. Écris d'abord un test qui reproduit le bug et vérifie qu'il échoue.
2. Corrige la cause à la racine avec le plus petit changement possible. Mets à jour les appelants, les fixtures et les tests que ce changement casse.

## 4. Vérifier
Dans `<wt>`, lance la commande « Test » de la section Workflow tickets du CLAUDE.md. À défaut, repère les commandes du projet dans `package.json` (scripts), `Makefile`, `pyproject.toml`, `Cargo.toml`, `*.csproj`, la CI (`.github/workflows`) ou le README. Lance d'abord le test ciblé (la commande « ciblé » de la ligne Test, s'il y en a une), puis la suite complète et le lint. Lance-les en mode silencieux (`-q`, `--silent`, `--reporter=dot`…) et ne lis que le résumé et les échecs : si l'outil n'a pas de mode silencieux, filtre la sortie (`2>&1 | tail -n 40`). Tout doit passer.

## 5. Commit
Écris un message `fix: <résumé>`, court et à l'impératif (le préfixe sert à `mise-en-prod` pour classer les commits et calculer la version), avec une ligne `Fixes #$ARGUMENTS` et la ligne Co-Authored-By prévue par la session.

## 6. PR, après confirmation
Montre le diff résumé (`git -C <wt> diff --stat origin/<base>`) et demande à l'utilisateur s'il veut pousser et ouvrir la PR. Seulement s'il dit oui :
```
git -C <wt> push -u origin HEAD
cd <wt> && gh pr create --base <base> --title "fix: <titre>" --body-file <fichier>
```
Écris le corps dans un fichier temporaire (scratchpad de la session ou dossier temporaire du système), et supprime-le après. Il contient : le résumé du changement, la cause, comment il a été testé, `Fixes #$ARGUMENTS`, et la ligne d'attribution prévue par la session.

Si un Project est lié au repo, passe l'issue en statut « In review » (procédures C et D du skill `project`).

Termine en donnant l'URL de la PR et le chemin du worktree. Indique la suite : `/ticket:merge <n° de PR>` fusionne la PR après confirmation, puis supprime le worktree, la branche locale et la branche distante. Si la PR a été fusionnée sur GitHub, la même commande fait seulement ce nettoyage. L'issue reste ouverte : `/ticket:mise-en-prod` la fermera et passera la carte en Done.
