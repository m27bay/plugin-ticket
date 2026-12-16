---
name: create
description: Rédige une issue GitHub (bug ou feature) à partir d'une description libre, puis la crée directement avec gh, dans un sous-agent. À utiliser pour « crée une issue », « ouvre un ticket pour… », « écris une issue ».
argument-hint: <description>
model: sonnet
context: fork
agent: general-purpose
---

# Rédiger une issue : $ARGUMENTS

## Garde-fous (toujours)
- Tu tournes dans un sous-agent : tu ne peux pas poser de question à l'utilisateur. Crée l'issue sans demander d'accord, sauf dans le cas du doublon (étape 2).
- N'utilise que des labels qui existent déjà : n'en crée aucun. Pas d'assignation ni de milestone, sauf si l'utilisateur le demande.
- Ne copie aucun secret, jeton, mot de passe ou donnée personnelle dans l'issue : masque-les avec `***`.

## 1. Comprendre
Détermine à partir de la description s'il s'agit d'un bug ou d'une feature. S'il manque des informations pour remplir le gabarit (étape 3), ne pose pas de question : la rubrique concernée recevra « À préciser ».

## 2. Contexte du repo (lecture seule)
- Si `.github/ISSUE_TEMPLATE/` existe, lis le gabarit qui correspond au type et suis sa structure à la place de celle de l'étape 3.
- Lance `gh label list` pour connaître les labels disponibles. Choisis ceux qui correspondent, par exemple `bug` ou `enhancement`.
- Cherche les doublons avec `gh issue list --search "<2-4 mots-clés>" --state all`. Si une issue proche existe, ne crée rien : rends son numéro, son titre et ton brouillon, et arrête-toi.
- Si un Project est lié au repo, récupère ses champs à choix unique avec les procédures A et B du skill `project` (si tu ne peux pas l'invoquer, lis `${CLAUDE_SKILL_DIR}/../project/SKILL.md`).
- Optionnel : utilise Grep et Read pour citer les fichiers concernés (`fichier:ligne`). Ne pose pas de diagnostic, ce rôle revient à `/ticket:triage`.

## 3. Rédiger
Titre : court et précis, sans préfixe `[BUG]` si un label donne déjà le type.

**Bug**
```
## Résumé
## Comportement observé
## Comportement attendu
## Étapes de reproduction
1. …
## Environnement
<OS, navigateur, version de l'application…>
## Pistes
<facultatif : fichiers concernés, logs (en masquant les secrets)>
```

**Feature**
```
## Besoin
<qui en a besoin, et pourquoi>
## Comportement attendu
## Critères d'acceptation
- [ ] <comportement vérifiable>
## Hors périmètre
```

Ne remplis pas une rubrique avec des inventions. Si une information manque, écris « À préciser ».

## 4. Champs du Project
Si un Project est lié au repo, choisis les valeurs de ses champs : Status = Backlog, et une valeur déduite de la description pour Priority, Size et les autres champs à choix unique (par exemple Lot). Laisse un champ vide si rien ne permet de le déduire.

## 5. Créer
Écris le corps dans un fichier temporaire, dans le scratchpad de la session ou dans le dossier temporaire du système, puis lance :
```
gh issue create --title "<titre>" --body-file <fichier> --label "<label1>,<label2>"
```
Supprime le fichier temporaire. Si un Project est lié au repo, ajoute-y l'issue et renseigne les champs choisis avec les procédures C et D du skill `project`. Rends l'URL et le numéro de l'issue, le titre, les labels, les champs du Project et les rubriques « À préciser », puis propose `/ticket:triage <n°>`.
