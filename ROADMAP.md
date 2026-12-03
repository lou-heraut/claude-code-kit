# Feuille de route

Ce qui reste à faire. Ce qui est livré part dans `CHANGELOG.md`.

## À reprendre

1. `project.md` (section « Les sessions ») et `kit-end` : Claude propose trop souvent de vider le contexte, alors qu'une longue session qui marche bien vaut plus qu'une reprise. Le proposer quand le travail devient brouillon, qu'on se perd dans un désaccord, ou que les sujets accumulés diluent la précision ; la longueur seule ne suffit pas.
2. Observer à l'usage les changements de la 1.2.0 : avec les repères de `project.md`, Claude écrit-il encore des choix comme des règles, demande-t-il trop souvent ? Avec `off-limits`, parle-t-il encore de la règle hors des lectures ?
3. Observer à l'usage les messages entre projets de `project.md`, revus le 3 décembre 2026 (essai et raisons dans le `CLAUDE.md`). Surtout : quand la roadmap de l'autre projet n'a pas suivi, Claude le dit-il à l'utilisateur au lieu de proposer une réponse (non essayé) ? Un message arrivé est-il annoncé dans les projets qui interdisent de signaler les fichiers non suivis, une fois leur exception ajoutée ? Et toujours : dépôt sans committer ni toucher au reste, commit sans renommer.
4. Utiliser `kit-worktime` quelques jours (lissage du tableau, noms d'activité, journées sans sessions parallèles), puis le publier dans une version.
5. Les accords de travail mineurs qu'il faut redonner à chaque session (committer, recopier dans l'installation) : où les tenir pour qu'ils durent, sans heurter la consigne de Claude Code de ne committer que sur demande. Le 3 décembre 2026, le classifieur du mode auto a refusé que Claude écrive lui-même un tel accord dans `CLAUDE.local.md` ; c'est donc à l'utilisateur de l'écrire.
6. Les injonctions contradictoires, entre une demande et les fichiers du projet ou entre deux fichiers : Claude s'arrête et le dit franchement, plutôt que de travailler autour et d'empiler. Le `CLAUDE.md` dit qu'une phrase générale sur la franchise ne changeait rien (20 octobre 2026) ; ici le cas est précis.

## Plus tard

- Règles optionnelles, que chacun installe ou non, par exemple un détecteur de secrets avant commit. Deux voies, chacune avec un défaut : l'imposer (il contrôlerait Claude) ou le proposer (un outil tiers à installer).
- AGENTS.md, le format commun à plusieurs agents de code. Claude Code lit maintenant un `AGENTS.md` à la place du `CLAUDE.md` (documentation, page *How Claude remembers your project*, relue le 22 octobre 2026).
- Copies d'éditeur des autres fichiers de secrets : `security.json` bloque celles d'un `.env` (`.env~`, `#.env*#`), pas celles de `.Renviron` ni de `~/.pgpass` ou `~/.netrc`. Les ajouter une à une, ou conseiller dans le README de ranger les sauvegardes de l'éditeur dans un dossier interdit à la lecture (fait sur un poste avec Emacs).
