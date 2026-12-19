# ticket — plugin Claude Code

Des skills pour travailler par issues GitHub :

- **`/ticket:create <description>`** : rédige une issue (bug ou feature) et la crée directement, dans un sous-agent.
- **`/ticket:triage <N>`** : analyse une issue en lecture seule et rend un plan de résolution (dans un sous-agent : seul le plan revient dans la conversation).
- **`/ticket:next`** : propose le prochain ticket du backlog du tableau, trié par priorité et taille (dans un sous-agent).
- **`/ticket:move <N> [colonne]`** : déplace l'issue dans une autre colonne (Status) du tableau ; sans colonne, liste les colonnes et demande.
- **`/ticket:fix <N>`** / **`/ticket:feature <N>`** : corrige un bug ou implémente une feature dans un worktree, puis ouvre une PR après confirmation.
- **`/ticket:merge <PR>`** : vérifie la revue et les checks, fusionne après confirmation, puis supprime le worktree et les branches. Sur une PR déjà fusionnée, fait seulement ce nettoyage (plus, pour un hotfix pas encore tagué, la fermeture des issues, le tag, le build et le report). Les issues restent ouvertes jusqu'à la mise en prod, sauf pour un hotfix (fermées et en Done dès la fusion).
- **`/ticket:hotfix <N>`** : corrige un bug depuis la branche de prod, PR vers la prod ; après `merge`, tag de correctif, build prod et PR de report dans la branche de base.
- **`/ticket:mise-en-prod [version]`** : tests, fusion de la branche de base dans la branche de prod, tag `vX.Y.Z`, push après confirmation, ferme les issues livrées et passe leur carte en Done, puis build prod.
- `project` : procédures GitHub Projects utilisées par les autres skills (le Project lié au dépôt, champs Status, Priority, Size…).
- `procedures` : procédures partagées appelées par `fix`, `feature`, `hotfix` et `merge` (renommage de la session au début d'un ticket, nettoyage du worktree et des branches, suite d'un hotfix fusionné).

## Installation

```
/plugin marketplace add m27bay/plugin-ticket
/plugin install ticket@plugin-ticket
```

Prérequis : `gh` connecté au dépôt (`gh auth login`), et le scope `project` pour utiliser un tableau (`gh auth refresh -s project`).

## Configuration par projet

Ajouter au `CLAUDE.md` du projet une section `## Workflow tickets` :

```markdown
## Workflow tickets

- Branche de base : develop               (défaut : branche par défaut du dépôt)
- Branche de prod : main
- Test : python -m unittest · ciblé : python -m unittest test_x.Classe.test_y
- Build prod : python outils/construire_exe.py prod   (défaut : aucun — lancé par mise-en-prod après le push)
- Notification prod : notif-prod.yml      (défaut : aucune — workflow déclenché par le push sur la prod)
```

Facultatif, pour économiser des appels à `gh` : les identifiants du Project. Les skills les donnent, prêts à coller, la première fois qu'ils les cherchent.

```markdown
- Project : 3 · owner mon-compte · id PVT_…
- Champ Status : PVTSSF_… · Backlog=… · In progress=… · In review=… · Done=…
- Champ Priority : PVTSSF_… · P0=… · P1=… · P2=…
```

Pour une commande Test, préférer un mode silencieux (`pytest -q`, `npm test --silent`) : les skills ne lisent que le résumé et les échecs.

`fix` et `feature` partent de la branche de base et lancent la commande Test (à défaut, celles trouvées dans le projet). `mise-en-prod` exige Branche de base, Branche de prod et Test. `hotfix` exige une Branche de prod différente de la branche de base.

Cycle : `create` → `next` → `triage` → `fix` / `feature` → `merge` → `mise-en-prod`, et `hotfix` → `merge` pour une urgence en prod.

## Personnaliser

Les skills sont du Markdown : forker le dépôt et modifier `skills/*/SKILL.md`. Pour un usage personnel sans plugin, copier les dossiers de `skills/` dans `~/.claude/skills/` (ils s'appellent alors `/fix`, `/triage`, etc.).
