---
name: merge
description: Fusionne une PR après vérification (revue, checks) et confirmation ; si elle part en prod (hotfix), ferme les issues liées et passe la carte en Done ; puis supprime le worktree et la branche. Sur une PR déjà fusionnée, fait seulement le nettoyage, plus la suite d'un hotfix pas encore tagué.
argument-hint: <pr-number>
disable-model-invocation: true
---

# Fusion de la PR #$ARGUMENTS

Dans ce skill, `$ARGUMENTS` désigne le numéro de la PR seul : retire un éventuel `#` et tout texte autour.
`<base>` et `<prod>` = « Branche de base » et « Branche de prod » de la section Workflow tickets du CLAUDE.md (à défaut : la branche par défaut du dépôt pour les deux).

## Garde-fous (toujours)
- Ne fusionne rien sans un oui explicite de l'utilisateur à l'étape 3. Jamais de force-push, jamais `--admin` pour contourner une protection de branche.
- Lance toutes les commandes depuis la copie principale (`<root>` = `git rev-parse --show-toplevel` de la copie principale, pas d'un worktree).

## 1. État de la PR
```
gh pr view $ARGUMENTS --json number,title,url,state,isDraft,baseRefName,headRefName,mergeable,reviewDecision,statusCheckRollup,closingIssuesReferences,body,mergeCommit
```
- `<head>` = `headRefName`.
- `<issues>` = les numéros de `closingIssuesReferences`. Si la liste est vide (GitHub ne relie les issues qu'aux PR qui visent la branche par défaut), prends les `#<n>` qui suivent un mot-clé de fermeture dans `body` (`fixes`, `closes`, `resolves` et leurs variantes, sans tenir compte de la casse).
- `state` = `CLOSED` : dis que la PR est fermée sans fusion et arrête-toi.
- `state` = `MERGED` (fusionnée hors de ce skill, par exemple sur GitHub) : si `baseRefName` est `<prod>` et que `<prod>` ≠ `<base>`, c'est un hotfix dont la suite n'a peut-être pas été faite. Lance `git fetch origin --tags`, puis `git tag --contains <mergeCommit.oid> --list "v*"`. Si la sortie est vide, fais la suite de l'étape 4 à partir de « Une issue ne passe en Done », qui revient à l'étape 5. Dans tous les autres cas, passe directement à l'étape 5 (nettoyage).

Méthodes de fusion autorisées par le dépôt :
```
gh repo view --json mergeCommitAllowed,squashMergeAllowed,rebaseMergeAllowed
```
`<methode>` = la première autorisée dans cet ordre : `--merge`, `--squash`, `--rebase`.

## 2. Vérifier
Arrête-toi et fais un rapport, sans rien fusionner, si :
- la PR est en brouillon (`isDraft`) ;
- `mergeable` vaut `CONFLICTING` ;
- `reviewDecision` vaut `CHANGES_REQUESTED` ;
- `reviewDecision` vaut `REVIEW_REQUIRED` : la protection de branche exige une approbation qui manque encore ; indique qui doit relire (`gh pr view $ARGUMENTS --json reviewRequests`) ;
- un check de `statusCheckRollup` est en échec ou encore en cours.

Liste aussi les fils de revue non résolus, pour information :
```
gh api graphql -f query='query($o:String!,$r:String!,$n:Int!){repository(owner:$o,name:$r){pullRequest(number:$n){reviewThreads(first:100){nodes{isResolved path line comments(first:1){nodes{author{login} body}}}}}}}' -F o='{owner}' -F r='{repo}' -F n=$ARGUMENTS --jq '.data.repository.pullRequest.reviewThreads.nodes[] | select(.isResolved | not) | {path, line, author: .comments.nodes[0].author.login, body: .comments.nodes[0].body}'
```

## 3. Confirmer
Affiche : titre, `<head>` → `baseRefName`, état des checks et de la revue, issues liées (`<issues>`), méthode de fusion (`<methode>`). Si `baseRefName` est `<prod>` et que `<prod>` ≠ `<base>`, précise que c'est un hotfix : la fusion part en prod. Demande : « Je fusionne la PR #$ARGUMENTS ? »

## 4. Fusionner (seulement après « oui »)
```
gh pr merge $ARGUMENTS <methode>
```
Sans `--delete-branch` : la branche est sans doute ouverte dans un worktree, le nettoyage s'en charge à l'étape 5. Si la commande échoue (protection de branche, revue obligatoire), montre l'erreur et arrête-toi.

Une issue ne passe en Done qu'une fois en prod. Selon `baseRefName` :
- **`<prod>`** (hotfix, ou `<prod>` = `<base>`) : la fusion part en prod. Pour chaque issue de `<issues>` encore ouverte (GitHub ne les ferme seul que si la PR vise la branche par défaut) :
  ```
  gh issue close <n> --comment "En prod : fusionné dans <baseRefName> par #$ARGUMENTS."
  ```
  Si un Project est lié au repo, passe chaque issue en statut « Done » (procédures A à D du skill `project`).
- **`<base>`, avec `<prod>` ≠ `<base>`** : ne ferme pas les issues et ne touche pas à leur Status : `/ticket:mise-en-prod` les fermera et les passera en Done. Fermer l'issue la ferait passer en Done par le workflow intégré du Project (« Item closed »). Si GitHub les a fermées seul (PR vers la branche par défaut), signale-le dans le rapport sans les rouvrir.

Si `baseRefName` est `<prod>` et que `<prod>` ≠ `<base>`, suis ensuite la procédure « Après un hotfix » du skill `procedures`, avec `<n>` = le numéro de la première issue de `<issues>` (à défaut, $ARGUMENTS), puis reviens à l'étape 5.

## 5. Nettoyage
Suis la procédure Nettoyage du skill `procedures`, avec `<head>`.

## 6. Rapport
URL de la PR, issues fermées (ou laissées ouvertes jusqu'à la mise en prod), statut du Project, et ce qui a été supprimé (worktree, branche locale, branche distante).
