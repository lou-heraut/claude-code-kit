# Journal des versions

Format [Keep a Changelog](https://keepachangelog.com/fr/1.1.0/), numérotation [SemVer](https://semver.org/lang/fr/).

## [Non publié]

### Ajouté

- Skill `kit-worktime` : le temps passé avec Claude Code sur les derniers jours (`/kit-worktime 2` pour hier et aujourd'hui), en frise par demi-heure et en un tableau par jour (projet, activité, date, début, fin, durée), à reporter dans un emploi du temps. Son script lit l'heure des messages, le dossier et le titre des sessions, jamais leur contenu.

### Modifié

- `rules/project.md` : la suite d'un message entre projets. Un message que git ne suit pas encore vient d'arriver, et Claude le lit et l'annonce. Chaque trace de ses points le cite, jusqu'au `CHANGELOG.md`, où le projet qui l'a écrit vient lire la suite. On ne lui écrit pas de réponse, et quand sa roadmap n'a pas suivi, Claude le dit à l'utilisateur. Un projet dont le `CLAUDE.md` interdit de signaler les fichiers non suivis a besoin d'une exception pour `dev/messages/`, sans quoi un message arrivé passe inaperçu une fois sur deux.

## [1.4.0] - 2026-12-02

### Modifié

- `rules/project.md` : ce qui manque à un autre projet s'écrit dans un message, plutôt que d'être corrigé d'ici. Claude le dépose dans le `dev/messages/` de l'autre projet (`AAAA-MM-JJ_projet.md`), sans rien toucher d'autre là-bas, et peut le compléter tant que l'autre projet ne l'a pas committé. Le projet qui le reçoit le committe tel quel, puis ses points partent dans `ROADMAP.md` ou `dev/decisions.md`. Tiré d'un échange entre deux projets, où des messages déposés à la racine de l'autre se retouchaient après coup, et où leur rangement avait cassé les renvois de l'expéditeur.

## [1.3.0] - 2026-10-22

### Ajouté

- `settings/project.json`, avec la règle `project` : coupe la mémoire automatique de Claude Code (`"autoMemoryEnabled": false`). Pour une installation existante, ajouter cette ligne à `~/.claude/settings.json`. Les notes déjà écrites restent dans `~/.claude/projects/<projet>/memory/` : les relire une fois, reporter ce qui sert dans des fichiers visibles, puis supprimer ces dossiers.

### Modifié

- `rules/project.md` : la phrase sur la mémoire automatique est retirée. Le réglage la rend inutile, et elle poussait Claude à y garder ses notes sur l'utilisateur.
- `rules/project.md` : « un seul endroit » vise ce qui évolue (un numéro de version, l'état du projet, ce qui reste à faire) ; une explication destinée à des lecteurs peut se redire ailleurs, à un autre niveau de détail. Avec la formulation large, Claude proposait de retirer d'un README une définition déjà présente dans `docs/`.
- `settings/security.json` : bloque aussi partout les fichiers d'environnement à tiret, un par instance (`.env-demo`) ; jusqu'ici, seuls ceux du projet ouvert l'étaient. Pour une installation existante, ajouter `Read(//**/.env-*)` après `Read(//**/.env.[a-df-z]*)`, et la ligne `.env-*` au filet git (étape 3 de l'installation).

## [1.2.0] - 2026-10-20

### Modifié

- `rules/off-limits.md` : la règle ne joue qu'au moment de lire ; conseils, organisation et choix des noms se font comme si elle n'existait pas. Seules les recherches dans le contenu excluent ces fichiers, et les noms restent visibles. Sans ces précisions, Claude mettait en garde contre le nom `private` quand personne n'en proposait.
- `rules/project.md` : `dev/decisions.md` porte des repères que Claude tient lui-même pour le prochain Claude (ce qu'il déferait ou referait sinon, avec sa raison) et qu'il change quand ils ne tiennent plus ; il demande seulement quand il doute. Les choix nés d'un audit n'y partent plus d'office.

## [1.1.0] - 2026-10-17

### Ajouté

- `rules/off-limits.md`, avec `settings/off-limits.json` : ce dont le nom contient `private` ou `privé`, fichier ou dossier, Claude ne le lit pas ; pour une variante proche (`prive` sans accent, une faute de frappe), il demande. La lecture en est interdite sous le dossier personnel. Le filet git de l'installation ignore les dossiers `private/`.

### Modifié

- `settings/security.json` : bloque aussi les copies qu'Emacs laisse à côté d'un `.env` (`.env~`, `#.env#`). Pour une installation existante, ajouter `Read(//**/.env~)` et `Read(//**/#.env*#)` après `Read(//**/.env.[a-df-z]*)`.

## [1.0.0] - 2026-10-11

### Ajouté

- `rules/security.md` : ne pas se connecter à d'autres machines, ne pas lire de secret, annoncer avant d'utiliser un accès au nom de l'utilisateur. Git n'est pas concerné.
- `settings/security.json` : interdit `ssh`, `scp`, `sftp`, `rsync` et la lecture des fichiers de secrets (`~/.ssh`, `.env` et ses variantes sauf `.env.example`, identifiants des outils, historiques shell) ; désactive les connecteurs claude.ai et le mode « tout accepter ».
- `rules/posture.md` : l'esprit du travail, en un paragraphe.
- `rules/project.md` : où vit l'information dans un projet (la racine, `docs/` pour la documentation publiée, `dev/` pour le travail : les choix qui émergent, les sources, les fichiers de travail des points devenus trop lourds, les audits datés), le passage de `ROADMAP.md` aux versions, tenu par Claude, les sessions, le `CLAUDE.md`, la langue.
- `rules/writing.md` : tableaux alignés, peu de tirets cadratins, pas de superlatif, choses nommées en mots plutôt que par leurs identifiants, faits sourcés, choix exposés en prose (petits choix en liste, sujet à comprendre présenté seul).
- Skills `kit-start`, `kit-end`, `kit-clean` et `kit-audit`, lancés seulement à la demande : reprendre le contexte, mettre à plat une session, nettoyer un projet, faire un audit daté.
- Installation en quatre étapes, la même pour chaque règle et chaque skill, dans le README.

[Non publié]: https://github.com/lou-heraut/claude-code-kit/compare/v1.4.0...HEAD
[1.4.0]: https://github.com/lou-heraut/claude-code-kit/releases/tag/v1.4.0
[1.3.0]: https://github.com/lou-heraut/claude-code-kit/releases/tag/v1.3.0
[1.2.0]: https://github.com/lou-heraut/claude-code-kit/releases/tag/v1.2.0
[1.1.0]: https://github.com/lou-heraut/claude-code-kit/releases/tag/v1.1.0
[1.0.0]: https://github.com/lou-heraut/claude-code-kit/releases/tag/v1.0.0
