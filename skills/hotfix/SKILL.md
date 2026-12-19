---
name: hotfix
description: Corrige un bug directement sur la branche de prod, sans livrer le reste de la branche de base — worktree depuis la prod, test, correctif, PR vers la prod après confirmation ; après fusion (via merge), tag de correctif, build prod et report dans la branche de base.
argument-hint: <issue-number>
disable-model-invocation: true
---

# Hotfix du ticket #$ARGUMENTS

Dans ce skill, `$ARGUMENTS` désigne le numéro de l'issue seul : retire un éventuel `#` et tout texte autour (`#12` devient `12`).
Lis la section « Workflow tickets » du CLAUDE.md : `<base>` = « Branche de base », `<prod>` = « Branche de prod », `<test>` = « Test », `<build>` = « Build prod » (ou « aucun »). Si `<prod>` manque ou vaut `<base>`, il n'y a pas de voie séparée vers la prod : arrête-toi et propose `/ticket:fix $ARGUMENTS`.

## Garde-fous (toujours)
- Ne jamais merger ici, ne jamais faire de force-push, ne jamais commiter directement sur `<base>` ni sur `<prod>`.
- Ne jamais modifier la copie de travail principale : tout se passe dans des worktrees.
- Le plus petit correctif possible : pas de refactor ni de feature dans un hotfix.
- Si un test échoue et que tu ne sais pas le corriger proprement, arrête-toi et fais un rapport : ne désactive pas de test, ne saute pas de hook.

## 1. Plan
Renomme la session : procédure « Renommer la session » du skill `procedures`, avec `<n>` = $ARGUMENTS et le type hotfix.
Si le plan de `/ticket:triage $ARGUMENTS` figure déjà dans la conversation, reprends-le. Sinon, invoque le skill `ticket:triage` avec `$ARGUMENTS` (outil Skill) : il analyse le code dans un sous-agent et ne renvoie que le plan. Ne refais pas cette analyse toi-même dans la conversation. Si tu ne peux pas l'invoquer, lance un sous-agent de type Plan chargé de suivre `${CLAUDE_SKILL_DIR}/../triage/SKILL.md` pour l'issue $ARGUMENTS, et reprends le plan qu'il rend. Si le ticket n'est pas un bug, arrête-toi : un hotfix ne sert qu'à corriger la prod.

## 2. Worktree depuis la prod
1. `<root>` = `git rev-parse --show-toplevel`. `git fetch origin --tags`.
2. Si la ligne `.claude/worktrees/` n'est pas dans `<root>/.git/info/exclude`, ajoute-la.
3. ```
   git worktree add -b hotfix/$ARGUMENTS-<slug-court> <root>/.claude/worktrees/hotfix-$ARGUMENTS origin/<prod>
   ```
   Si le dossier ou la branche existe déjà : si sa PR est fusionnée (`gh pr list --head <branche> --state merged`), suis la procédure Nettoyage du skill `procedures` avec `<head>` = cette branche et arrête-toi ; sinon, demande s'il faut reprendre le travail existant.
4. `<wt>` = ce chemin absolu. Toutes les commandes passent par `git -C <wt>` ou `cd <wt> && …`. Installe les dépendances dans `<wt>` si le projet en a, en mode silencieux (`npm ci --silent`, `pip install -q`…).
5. Si un Project est lié au repo, passe l'issue en « In progress » (procédures A à D du skill `project`).

## 3. Test, puis correctif
1. Écris d'abord un test qui reproduit le bug sur le code de prod et vérifie qu'il échoue.
2. Corrige la cause avec le plus petit changement possible.

## 4. Vérifier
Lance `<test>` dans `<wt>` (à défaut, les commandes de test du projet), en mode silencieux, et ne lis que le résumé et les échecs (`2>&1 | tail -n 40` si l'outil n'a pas de mode silencieux). Tout doit passer.

## 5. Commit et PR, après confirmation
1. Commit `fix: <résumé>`, avec une ligne `Fixes #$ARGUMENTS` et la ligne Co-Authored-By prévue par la session.
2. Montre `git -C <wt> diff --stat origin/<prod>` et demande s'il faut pousser et ouvrir la PR **vers `<prod>`**. Seulement s'il dit oui :
   ```
   git -C <wt> push -u origin HEAD
   cd <wt> && gh pr create --base <prod> --title "fix: <titre>" --body-file <fichier>
   ```
   Corps (fichier temporaire supprimé après) : le bug, la cause, le test, `Fixes #$ARGUMENTS`, la mention « Hotfix : report dans `<base>` après fusion », la ligne d'attribution prévue par la session.
3. Si un Project est lié au repo, passe l'issue en « In review ».

Termine en donnant l'URL de la PR et en indiquant la suite : `/ticket:merge <n° de PR>`, qui fusionne, puis tague, construit et reporte le correctif dans `<base>` (procédure « Après un hotfix » du skill `procedures`).
