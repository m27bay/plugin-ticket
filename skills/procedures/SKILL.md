---
name: procedures
description: Procédures partagées du plugin ticket — renommage de la session au début d'un ticket, nettoyage du worktree et des branches d'une PR fusionnée, suite d'un hotfix fusionné (tag, build prod, report dans la branche de base). Appelées par fix, feature, hotfix et merge.
user-invocable: false
---

# Procédures partagées

Ces procédures sont appelées par `fix`, `feature`, `hotfix` et `merge`. Lance toutes les commandes depuis la copie principale : `<root>` = `git rev-parse --show-toplevel` de la copie principale, pas d'un worktree.
Réglages lus dans la section « Workflow tickets » du CLAUDE.md : `<base>` = « Branche de base » (à défaut : branche par défaut du dépôt), `<prod>` = « Branche de prod » (à défaut : `<base>`), `<test>` = « Test » (à défaut : les commandes de test du projet), `<build>` = « Build prod » (à défaut : « aucun »).

## Renommer la session
Entrée : `<n>`, le numéro de l'issue, et le type de ticket (fix, feature ou hotfix).

1. Titre : `#<n> <titre de l'issue>`, préfixé `hotfix ` pour un hotfix, tronqué à 60 caractères environ. Si le titre de l'issue n'est pas déjà connu : `gh issue view <n> --json title -q .title`.
2. Si un outil de titre de session est disponible (par exemple `set_session_title`, à charger via ToolSearch s'il est seulement listé comme différé), appelle-le avec ce titre.
3. Sinon, indique en une ligne à l'utilisateur qu'il peut taper `/rename <titre>`. Ne bloque pas le workflow : continue sans attendre.

## Nettoyage
Entrée : `<head>`, la branche de la PR fusionnée.

Ne supprime un worktree qui contient des modifications non commitées qu'après l'accord de l'utilisateur.

1. `git fetch --prune origin`
2. Trouve le worktree de la branche : `git worktree list --porcelain`, bloc qui contient `branch refs/heads/<head>`. On l'appellera `<wt>`.
3. Si `<wt>` existe :
   - `git -C <wt> status --porcelain` : si la sortie n'est pas vide, montre-la et demande s'il faut quand même supprimer ; sans oui, arrête-toi ;
   - `git worktree remove <wt>` (ajoute `--force` seulement après ce oui).
4. Branche locale : si `git rev-parse --verify --quiet refs/heads/<head>` réussit, `git branch -D <head>` (`-D` car une fusion par commit de merge, squash ou rebase n'est pas vue comme intégrée à la branche courante).
5. Branche distante : si `git ls-remote --heads origin <head>` renvoie une ligne, `git push origin --delete <head>`.
6. Worktree de build d'un hotfix : seulement si `<head>` est `chore/report-hotfix-<n>` (la PR de report clôt le cycle du hotfix) et que `<root>/.claude/worktrees/build-<n>` figure dans `git worktree list`. Il contient le livrable du hotfix : demande « Je supprime le worktree de build build-<n> (et le livrable qu'il contient) ? ». Seulement après oui, `git worktree remove --force <root>/.claude/worktrees/build-<n>` (`--force` car les fichiers produits par le build ne sont pas suivis par git). Sans oui, laisse-le et donne son chemin.

## Après un hotfix
Entrée : `<n>`, le numéro de l'issue corrigée (à défaut, celui de la PR de hotfix), une fois la PR fusionnée dans `<prod>`. Ne jamais faire de force-push ni commiter directement sur `<base>` ou `<prod>`.

1. **Tag.** `git fetch origin --tags`. Dernier tag : `git describe --tags --abbrev=0 --match "v[0-9]*" origin/<prod>` ; la version est ce tag avec le correctif + 1 (`v1.4.2` → `v1.4.3`, `v0.0.1` s'il n'y a aucun tag). Vérifie qu'elle n'existe pas (`git tag -l`). Demande : « Je pose et pousse le tag vX.Y.Z sur <prod> ? » Seulement après oui :
   ```
   git tag -a vX.Y.Z origin/<prod> -m "Hotfix vX.Y.Z"
   git push origin refs/tags/vX.Y.Z
   ```
2. **Build prod.** Si `<build>` vaut « aucun », passe à l'étape 3. Sinon, ne le lance jamais depuis `<root>`, dont la branche ouverte n'est pas celle de la prod : construis le commit tagué dans un worktree dédié. Si la ligne `.claude/worktrees/` n'est pas dans `<root>/.git/info/exclude`, ajoute-la. `<wtb>` = `<root>/.claude/worktrees/build-<n>`.
   ```
   git worktree add --detach <wtb> vX.Y.Z
   cd <wtb> && <build>
   ```
   (sans tag posé à l'étape 1 : `origin/<prod>` à la place de `vX.Y.Z`). Pour l'environnement (venv, `node_modules`…), utilise celui de `<root>` sans rien y installer, ou installe les dépendances dans `<wtb>`. Garde `<wtb>` : le livrable s'y trouve ; le Nettoyage de la PR de report proposera de le supprimer. S'il échoue, montre l'erreur et continue : le tag est publié, seul le build reste à faire, dans `<wtb>`.
3. **Report dans la branche de base.** Si la ligne `.claude/worktrees/` n'est pas dans `<root>/.git/info/exclude`, ajoute-la. `<wt2>` = `<root>/.claude/worktrees/report-<n>`.
   ```
   git worktree add -b chore/report-hotfix-<n> <wt2> origin/<base>
   git -C <wt2> merge --no-ff origin/<prod> -m "Merge branch '<prod>' : report du hotfix #<n>"
   ```
   En cas de conflit : `git -C <wt2> merge --abort`, liste les fichiers en conflit et arrête-toi en laissant le worktree. Sinon, lance `<test>` dans `<wt2>` ; tout doit passer. Demande s'il faut pousser et ouvrir la PR vers `<base>`, puis, après oui :
   ```
   git -C <wt2> push -u origin HEAD
   cd <wt2> && gh pr create --base <base> --title "chore: report du hotfix vX.Y.Z" --body-file <fichier>
   ```
   Écris le corps dans un fichier temporaire (scratchpad de la session ou dossier temporaire du système), et supprime-le après. Cette PR se fusionne ensuite avec `/ticket:merge`, qui supprime aussi ce worktree.
4. **Rapport** : version, commit de `<prod>`, résultat du build, URL de la PR de report.
