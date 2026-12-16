---
name: project
description: Procédures GitHub Projects (v2) utilisées par les autres skills du plugin ticket — trouver le Project du repo, ajouter une issue, changer Status/Priority/Size ou un autre champ, lire le backlog. À utiliser pour « ajoute l'issue au project », « passe le ticket en In progress ».
user-invocable: false
---

# GitHub Project du repo courant

Ces procédures sont appelées par `create`, `fix`, `feature`, `hotfix`, `merge`, `mise-en-prod`, `move` et `next`. Si une opération sur le Project échoue, signale-le en une ligne et continue le flux principal : une issue ou une PR ne doit jamais être bloquée à cause du Project. Ne supprime ni n'archive jamais un élément du Project.

## Identifiants en cache (CLAUDE.md)
Les procédures A et B ne servent qu'à trouver des identifiants qui ne changent pas. Si la section « Workflow tickets » du CLAUDE.md du projet les contient, prends-les là et saute A et B :
```
- Project : <num> · owner <owner> · id <pid>
- Champ Status : <field-id> · Backlog=<option-id> · In progress=<option-id> · In review=<option-id> · Done=<option-id>
- Champ Priority : <field-id> · P0=<option-id> · P1=<option-id> · P2=<option-id>
```
(une ligne `Champ …` par champ à choix unique). Si un identifiant en cache est refusé par `gh`, ou si une option cherchée n'y figure pas, refais A et B.
Si ces lignes manquent et que tu as fait A et B, donne-les une fois par conversation, à la fin de ton rapport, toutes prêtes à coller dans la section « Workflow tickets » : les prochains appels s'en serviront. Ne modifie pas le CLAUDE.md toi-même.

## A. Trouver le Project
```
gh repo view --json projectsV2 --jq '.projectsV2.Nodes[] | select(.closed | not) | {number, id, title, resourcePath}'
```
- **Aucun Project** : indique « pas de Project lié à ce repo » et saute toutes les étapes Project.
- **Plusieurs Projects** : demande lequel utiliser, une seule fois par conversation.
- Retiens :
  - `<num>` = `number` ;
  - `<pid>` = `id` (`PVT_…`) ;
  - `<owner>` = le login qui suit `/users/` ou `/orgs/` dans `resourcePath`.

## B. Champs et options
```
gh project field-list <num> --owner <owner> --format json --jq '.fields[] | select(.type == "ProjectV2SingleSelectField") | {id, name, options: [.options[] | {id, name}]}'
```
Pour chaque champ à choix unique (Status, Priority, Size…), retiens l'`id` du champ et l'`id` de chaque option. Compare les noms sans tenir compte de la casse : « In progress » doit correspondre à « In Progress ». Si l'option recherchée n'existe pas, montre les options disponibles et demande laquelle utiliser.

## C. Ajouter une issue, ou retrouver son élément
```
gh project item-add <num> --owner <owner> --url <url-de-l-issue> --format json --jq .id
```
Si l'issue est déjà dans le Project, la commande renvoie l'élément existant. Elle sert donc aussi à obtenir `<item>` (`PVTI_…`).

## D. Changer un champ à choix unique
```
gh project item-edit --id <item> --project-id <pid> --field-id <field-id> --single-select-option-id <option-id>
```

## E. Lire les éléments
```
gh project item-list <num> --owner <owner> --format json --limit 500
```
Chaque élément contient :
- `content.type` : `Issue`, `PullRequest` ou `DraftIssue` ;
- `content.number`, `content.repository` (`owner/repo`), `content.title` et `content.body` ;
- les champs, en minuscules : `status`, `priority`, `size`, etc.
