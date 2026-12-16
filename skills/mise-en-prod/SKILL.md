---
name: mise-en-prod
description: Met la branche de base en prod — tests, fusion dans la branche de prod dans un worktree, tests, tag vMAJEUR.MINEUR.CORRECTIF, push après confirmation, tickets livrés fermés et passés en Done, puis build prod s'il y en a un. Réglages lus dans la section Workflow tickets du CLAUDE.md.
argument-hint: "[version, ex. v1.2.0]"
disable-model-invocation: true
---

# Mise en prod

Lis la section « Workflow tickets » du CLAUDE.md du projet :
- `<base>` = « Branche de base » (ex. `develop`) ;
- `<prod>` = « Branche de prod » (ex. `main`) ;
- `<test>` = « Test » : la commande qui lance tous les tests ;
- `<build>` = « Build prod » : la commande qui construit le livrable de prod, ou « aucun » ;
- `<notif>` = « Notification prod » : le workflow GitHub déclenché par le push sur `<prod>`, ou « aucune ».

S'il manque `<base>`, `<prod>` ou `<test>`, arrête-toi : la configuration est décrite dans le README du plugin. Sans « Build prod » ni « Notification prod », prends « aucun ».
Si `$ARGUMENTS` contient une version (`v1.2.0` ou `1.2.0`), elle remplace la version calculée à l'étape 6.

## Garde-fous (toujours)
- Ne jamais faire de force-push, ne jamais commiter sur `<base>`, ne jamais modifier la copie de travail principale : tout se passe dans le worktree.
- Si un test échoue ou si la fusion est en conflit, arrête-toi et fais un rapport : ne corrige rien ici, ne désactive aucun test, ne saute aucun hook.
- Ne pousse rien sans un oui explicite de l'utilisateur à l'étape 7 : le push sur `<prod>` publie la mise en prod (et déclenche `<notif>` s'il y en a un).

## 1. État
1. `<root>` = `git rev-parse --show-toplevel`.
2. `git fetch origin --tags`
3. `git rev-list --count origin/<prod>..origin/<base>` : si 0, dis « rien à mettre en prod » et arrête-toi.
4. Pour information : `gh pr list --base <base> --state open`. Ces PR ne partiront pas en prod ; signale-les sans t'arrêter.

## 2. Worktree
1. Si la ligne `.claude/worktrees/` n'est pas dans `<root>/.git/info/exclude`, ajoute-la.
2. `git worktree add --detach <root>/.claude/worktrees/prod origin/<base>`. Si le dossier existe déjà, arrête-toi et demande s'il faut le supprimer.
3. `<wt>` = ce chemin absolu. Toutes les commandes suivantes passent par `git -C <wt>` ou `cd <wt> && …`.

## 3. Tests de la branche de base, avant la fusion
Lance `<test>` dans `<wt>` (`cd <wt> && <test>`), en mode silencieux : ne lis que le résumé et les échecs (`2>&1 | tail -n 40` si l'outil n'a pas de mode silencieux). Si la commande dépend d'un environnement de la copie principale (venv, `node_modules`…), utilise celui de `<root>`, sans rien installer dans `<root>`.
Si un test échoue, ou si l'environnement manque : `<base>` n'est pas prête, arrête-toi et montre la cause. Le worktree reste en place pour enquêter.

## 4. Fusion dans la branche de prod
```
git -C <wt> checkout -q --detach origin/<prod>
git -C <wt> merge --no-ff origin/<base> -m "Merge branch '<base>'"
```
En cas de conflit : `git -C <wt> merge --abort`, liste les fichiers en conflit et arrête-toi.

## 5. Tests après la fusion
Relance `<test>` dans `<wt>`. Tout doit passer.

## 6. Version
1. Dernier tag : `git -C <wt> describe --tags --abbrev=0 --match "v[0-9]*" origin/<prod>`. S'il n'y en a pas, propose `v1.0.0` et passe à l'étape 6 bis.
2. Sinon, depuis ce tag (`<tag>..HEAD`, commits hors fusions), première règle qui s'applique :
   - **majeure** : un sujet `type!:` ou `type(portée)!:` (`git log --no-merges --format=%s`), ou un corps contenant `BREAKING CHANGE` (`git log --no-merges --grep "BREAKING CHANGE"`) ;
   - **mineure** : au moins un sujet `feat:` ou `feat(portée):` ;
   - **correctif** sinon.
3. Une version passée en argument l'emporte ; vérifie qu'elle n'existe pas déjà (`git tag -l <version>`).

## 6 bis. Tickets livrés
Les issues fusionnées dans `<base>` restent ouvertes jusqu'ici : c'est la mise en prod qui les passe en Done. `<issues>` = l'union, sans doublon, de :
- les issues liées aux PR de la plage : numéros `<P>` lus dans `git -C <wt> log --format=%s origin/<prod>..HEAD` (sujets `Merge pull request #<P> from …`, ou finissant par `(#<P>)` après un squash), puis `gh pr view <P> --json closingIssuesReferences` pour chacun ;
- les issues citées avec un mot-clé de fermeture (`fixes`, `closes`, `resolves` et leurs variantes, sans tenir compte de la casse, suivis de `#<n>`) dans `git -C <wt> log --format=%B origin/<prod>..HEAD`.

Les correctifs de hotfix déjà en prod sont hors de cette plage : ils sont passés en Done à leur fusion.

## 7. Récapitulatif et confirmation
Affiche :
- la version proposée et le dernier tag ;
- le nombre de commits ajoutés à `<prod>` (`git -C <wt> rev-list --count --no-merges origin/<prod>..HEAD`) ;
- les nouvelles fonctionnalités : sujets `feat` de `git -C <wt> log --no-merges --format=%s origin/<prod>..HEAD` ;
- le nombre de corrections et autres commits ;
- les tests (étapes 3 et 5) : verts ;
- les tickets livrés (`<issues>`, avec leur titre) : ils seront fermés et passés en Done.

Puis demande : « Pousser <prod> et le tag vX.Y.Z ? » L'utilisateur peut corriger la version. Sans oui explicite, arrête-toi en laissant le worktree.

## 8. Publication
```
git -C <wt> tag -a vX.Y.Z -m "Mise en prod vX.Y.Z"
git -C <wt> push --atomic origin HEAD:refs/heads/<prod> refs/tags/vX.Y.Z
```
`--atomic` : la branche et le tag partent ensemble ou pas du tout. Si le push est refusé (`<prod>` a bougé), supprime le tag local (`git -C <wt> tag -d vX.Y.Z`), arrête-toi et fais un rapport.

## 9. Tickets en Done
Seulement une fois le push réussi. Pour chaque issue de `<issues>` :
- si elle est encore ouverte (GitHub ferme seul celles dont un commit dit `Fixes #<n>` quand `<prod>` est la branche par défaut) :
  ```
  gh issue close <n> --comment "Mis en prod dans vX.Y.Z."
  ```
- si un Project est lié au repo, passe-la en statut « Done » (procédures A à D du skill `project`), même si elle était déjà fermée.

## 10. Build prod
Si `<build>` vaut « aucun », retire le worktree (`git worktree remove <wt>`) et passe à l'étape 11.
Sinon, lance `<build>` **dans `<wt>`** (`cd <wt> && <build>`), qui est exactement le commit tagué : jamais depuis `<root>`, dont la branche ouverte n'est pas celle de la prod. Pour l'environnement (venv, `node_modules`…), fais comme à l'étape 3.
Garde le worktree : le livrable s'y trouve, et le supprimer l'effacerait. La prochaine mise en prod proposera de le supprimer (étape 2).
Si le build échoue (outil manquant, par exemple), montre l'erreur et arrête-toi : `<prod>` et le tag sont déjà publiés, seul le build reste à faire, dans `<wt>`.

## 11. Rapport
Version, commit de `<prod>`, tickets fermés et passés en Done, chemin du livrable (sous `<wt>`) si le build en annonce un, et, si `<notif>` n'est pas « aucune », l'état de son exécution : `gh run list --workflow <notif> --limit 1`.
