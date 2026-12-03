# claude-skills

Mes skills [Claude Code](https://docs.claude.com/en/docs/claude-code) personnels, packagés en plugin installable.

## Skills inclus

| Skill | Description |
|---|---|
| `review-pr` | Review structurée et actionnable d'une pull request GitHub |
| `review-diff` | Méthode de review commune à `review-pr` et `ticket-to-pr`, utilisable seule sur la branche courante sans PR : dimensions, auto-réfutation, severity gate, et confirmation au runtime de chaque blocker et major. Ne modifie pas le code |
| `review-retro` | Analyse des retours reçus sur mes propres PR : taux par taille, période et relecteur, classement de chaque remarque, puis ce que la self-review aurait dû voir, transformé en propositions pour `review-diff`, `ticket-to-pr` ou la checklist du dépôt. Lecture seule sur GitHub, n'applique rien sans accord |
| `wtm` | Usage de [worktree-manager](https://github.com/Hy0sh/worktree-manager) : worktree git avec sa stack Docker isolée, plus les disciplines d'isolation et de preuve runtime. Le dépannage est dans `troubleshooting.md`, lu seulement quand une commande échoue |
| `wtm-setup` | Enregistrement d'un projet dans le registre `wtm`, ou changement de ses réglages : lecture du compose, questions limitées à ce qu'il ne dit pas, puis la commande `wtm project create` ou `edit` à lancer soi-même |
| `dailysum` | Portion personnelle du daily sum collaboratif (commits du jour, enrichissement PR/Jira) à coller dans Slack |
| `pr-watch` | État de mes PR ouvertes en une passe (conflits, CI, fils de review non résolus, piles), puis liste d'actions ordonnée. Lecture seule |
| `notify-pr-slack` | Annonce d'une PR sur le canal Slack du projet pour demander une review |
| `jira-read` | Lecture de Jira : clé du ticket depuis la branche, les commits ou la PR, ticket complet avec commentaires, recherche JQL. acli d'abord, MCP Atlassian en secours. Lecture seule |
| `sprint-check` | Mes tickets Jira confrontés à l'état réel du code (PR mergées, ouvertes, en draft) : statuts faux, tickets libres dans mes épics, prochain ticket à prendre. Lecture seule |
| `ticket-to-pr` | Un ticket Jira mené jusqu'à la PR : antériorité, faisabilité, worktree `wtm`, plan, implémentation par sous-agents, recette, gates, avec quatre portes de validation. S'appuie sur les skills du projet quand il en a, et demande sinon comment recetter et comment committer |
| `demo-pr` | Démonstration d'une PR ou d'une branche : vidéo seulement pour un parcours sur plusieurs écrans, sinon deux ou trois captures. Préparation des données par le produit, cas nominal seul filmé headless avec `demo-rec`, autres états en captures, puis un seul retour humain (ok, ou ko avec l'étape). Tient une recette de démo par repo. Ne modifie pas le code |
| `demo-rec` | Usage de [demo-rec](https://github.com/thetribeio/scenario-demo-recorder) : filmer une web app (ou un terminal) en headless depuis un scénario YAML au vocabulaire fermé, avec les attendus vérifiés à l'écran, les sous-titres sous la page et le sommaire ; cycle `check`, `rehearse`, `film`, attentes longues coupées, film long en morceaux assemblés par `join`, et pièges des vraies applis |
| `test-sheet` | Fiche de test manuel d'une branche relue, avant qu'elle soit poussée : un script lancé en une ligne qui monte la stack `wtm`, attend qu'elle réponde, applique les reprises connues du dépôt, crée comptes et données, affiche identifiants et code de second facteur et ouvre les écrans à tester ; puis une checklist « fais X, tu dois voir Y » en page HTML, captures à côté des maquettes. La partie commune est livrée avec la skill (`test-sheet-lib.sh`, `sheet-template.html`) et recopiée dans chaque script, qui ne dépend d'aucun autre fichier. N'écrit pas de code |
| `overlapping-prs` | Découpage de PR qui se recoupent (mêmes fichiers, même chaîne de migrations, même code partagé), quel que soit le sujet qui les regroupe, pour qu'elles cessent de se marcher dessus : PR socle d'abord, ordre de merge fixé et pile qui le suit, migration en dernier commit régénérée au merge plutôt que renumérotée. Planifie, ne rebase ni ne pousse |
| `visual-plan` | Rendu d'un plan (ou d'une analyse) markdown en page HTML autonome pour la relecture humaine : fichier `.html` à côté du markdown, même nom, sans JavaScript ; un arbre d'affirmations numérotées (ce que voit le user, comment, où), dont le premier niveau lu seul fait le résumé, une illustration par affirmation, des phrases courtes dans la langue du lecteur ; choix sous les lettres du markdown avec la reco mise en avant et l'affirmation qu'ils changent, parcours en mini-écrans, couches et fichiers, arbre de décision, pile de merge, cas limites ; vérifié au navigateur. Le markdown reste la source que lisent les agents |
| `vault-update` | Mise à jour automatique d'un vault Obsidian (`~/notes`) qui sert de mémoire à Claude : `commun/` chargé partout, `projets/<x>/` chargé dans le repo du projet via un lien symbolique `CLAUDE.local.md`. Propose ce qu'il faut retenir de la session, compare les notes projet au Studio et montre chaque écart sans trancher, écrit et commite de lui-même dès qu'un fait durable apparaît, et ne demande que pour un écart avec la source de vérité |

## Configuration par repo

Ce que les skills apprennent d'un repo est rangé hors du plugin, pour qu'une mise à jour
ne l'écrase pas, dans `~/.config/hy0sh-skills/repos/<owner>/<repo>/`. Chaque fichier est
écrit par la skill la première fois qu'elle pose la question, et reste modifiable à la
main :

| Fichier | Écrit par | Contenu |
|---|---|---|
| `slack.json` | `notify-pr-slack` | le canal de review : `channel_id`, `name` |
| `acceptance.md` | `ticket-to-pr` | `skill: <nom>`, ou le descriptif de la recette runtime |
| `commits.md` | `ticket-to-pr` | `skill: <nom>`, ou la convention de commits et de PR |
| `demo/recipe.md` | `demo-pr` | la recette de démo : comptes, réglages et workers à activer, libellés du menu, composants maison, pièges, remise à zéro |
| `test-sheet/hooks.sh` | `test-sheet` | les reprises connues des stacks du dépôt (`ts_on_stall`) et sa commande de code de second facteur (`ts_totp_cmd`) |

Le plugin installe aussi quatre hooks : un index des skills du plugin, une ligne par
skill lue dans son `SKILL.md`, remis au modèle à chaque ouverture de session parce que
Claude Code retire les descriptions de sa liste de skills quand elle devient trop longue ;
le chargement de la skill `wtm` à l'ouverture
d'une session dans un projet enregistré, doublé d'un rappel d'adoption quand le
worktree est un que `wtm` ne connaît pas ; un garde-fou qui refuse un `wtm create`
depuis une session isolée par Claude Code, dont les éditions n'atteindraient jamais le
worktree créé, et demande l'accord avant une commande Docker qui viserait la stack du
checkout principal depuis un worktree ; et un `wtm clean -y` détaché en fin de session,
après que Claude Code a supprimé son worktree. Les trois hooks `wtm` sortent sans rien
faire hors projet `wtm`, ou si `wtm`, `jq` ou docker manquent ; l'index, seulement si
`jq` manque.

## Installation

```bash
# Dans Claude Code
/plugin marketplace add Hy0sh/claude-skills
/plugin install hy0sh-skills
```

## Installation manuelle (sans plugin)

Copie les dossiers voulus dans `~/.claude/skills/` :

```bash
cp -R skills/review-pr ~/.claude/skills/
cp -R skills/review-diff ~/.claude/skills/
cp -R skills/review-retro ~/.claude/skills/
cp -R skills/wtm ~/.claude/skills/
cp -R skills/wtm-setup ~/.claude/skills/
cp -R skills/dailysum ~/.claude/skills/
cp -R skills/pr-watch ~/.claude/skills/
cp -R skills/notify-pr-slack ~/.claude/skills/
cp -R skills/jira-read ~/.claude/skills/
cp -R skills/sprint-check ~/.claude/skills/
cp -R skills/ticket-to-pr ~/.claude/skills/
cp -R skills/demo-pr ~/.claude/skills/
cp -R skills/demo-rec ~/.claude/skills/
cp -R skills/test-sheet ~/.claude/skills/
```

## Structure

```
claude-skills/
├── .claude-plugin/
│   ├── marketplace.json   # déclare le marketplace + le plugin hy0sh-skills
│   └── plugin.json        # métadonnées du plugin
├── hooks/
│   ├── hooks.json         # PreToolUse, SessionStart et SessionEnd
│   ├── skills-index       # une ligne par skill du plugin, remise au modèle au démarrage
│   ├── wtm-context        # charge la skill wtm, et signale un worktree non adopté
│   ├── wtm-guard          # refuse un `wtm create` depuis une session isolée par Claude
│   │                      # Code, demande l'accord sur un docker qui viserait la mauvaise stack
│   └── wtm-sweep          # `wtm clean -y` quand un worktree disparaît
└── skills/
    ├── review-pr/
    │   └── SKILL.md
    ├── review-diff/
    │   └── SKILL.md
    ├── review-retro/
    │   ├── SKILL.md
    │   ├── classify-prompt.md
    │   └── scripts/       # collecte des retours via gh, puis agrégation des classements
    ├── wtm/
    │   ├── SKILL.md
    │   └── troubleshooting.md
    ├── wtm-setup/
    │   └── SKILL.md
    ├── dailysum/
    │   └── SKILL.md
    ├── pr-watch/
    │   └── SKILL.md
    ├── notify-pr-slack/
    │   └── SKILL.md
    ├── jira-read/
    │   └── SKILL.md
    ├── sprint-check/
    │   └── SKILL.md
    ├── ticket-to-pr/
    │   └── SKILL.md
    ├── demo-pr/
    │   └── SKILL.md
    ├── demo-rec/
    │   └── SKILL.md
    └── test-sheet/
        ├── SKILL.md
        ├── test-sheet-lib.sh     # stack attendue, reprises, réessais, code TOTP, écrans ouverts ; `selftest`
        └── sheet-template.html   # page de la fiche, boutons « Copier » compris
```
