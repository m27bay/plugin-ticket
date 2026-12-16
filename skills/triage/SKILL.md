---
name: triage
description: Analyse un ticket GitHub Issue sans rien modifier, puis produit un plan de résolution (cause probable, fichiers, test, risques). À utiliser pour « analyse le ticket #12 », « triage issue 12 », « que faut-il faire pour l'issue … ».
argument-hint: <issue-number>
allowed-tools: Read, Grep, Glob, Bash(gh issue view:*), Bash(gh repo view:*), Bash(git log:*), Bash(git status:*)
model: opus
context: fork
agent: Plan
---

# Triage du ticket #$ARGUMENTS

Analyse en lecture seule : ne modifie aucun fichier, ne crée ni branche ni commit.

## 1. Lire le ticket
Lance `gh issue view $ARGUMENTS --comments`. Si la commande échoue (pas de numéro, `gh` non authentifié, repo sans remote GitHub), indique la cause et arrête-toi.

## 2. Qualifier le ticket
- Type : bug, feature ou question.
- Le ticket contient-il assez d'informations pour agir ? Pour un bug : comportement attendu et comportement observé, étapes de reproduction, version. Pour une feature : le besoin et le comportement attendu. S'il en manque, liste les questions à poser à l'auteur et arrête-toi.

## 3. Localiser le code
Avec Grep, Glob et Read, trouve le code concerné. Remonte depuis les messages d'erreur, les noms de fonctions et les routes cités dans le ticket. Lis les appelants de chaque fonction suspecte, ainsi que les tests existants.

## 4. Rendre le plan
Réponds avec ce format, en restant court :

```
## Ticket #<n> — <titre>
Type : bug | feature | question
Cause probable / Besoin : <1-3 phrases, avec fichier:ligne>
Reproduction / Critères d'acceptation : <commande ou étapes / comportements vérifiables>
Changement proposé : <fichiers à modifier et ce qui change>
Test à ajouter : <fichier de test et cas couvert>
Risques : <appelants impactés, données, compatibilité>
```

Tu ne poses un commentaire sur le ticket (`gh issue comment`) que si l'utilisateur le demande explicitement. Pour enchaîner : `/ticket:fix $ARGUMENTS` pour un bug, `/ticket:feature $ARGUMENTS` pour une feature.
