# Feuille de route

Ce qui reste à faire. Ce qui est livré part dans `CHANGELOG.md`.

## À reprendre

1. `project.md` (section « Les sessions ») et `kit-end` : Claude propose trop souvent de vider le contexte, alors qu'une longue session qui marche bien vaut plus qu'une reprise. Le proposer quand le travail devient brouillon, qu'on se perd dans un désaccord, ou que les sujets accumulés diluent la précision ; la longueur seule ne suffit pas.
2. Observer à l'usage les changements de la 1.2.0 : avec les repères de `project.md`, Claude écrit-il encore des choix comme des règles, demande-t-il trop souvent ? Avec `off-limits`, parle-t-il encore de la règle hors des lectures ?
3. Les messages entre projets de `project.md` (1.4.0), à reprendre à tête reposée. Constats du 3 décembre 2026, dont un essai sur deux projets factices :
   - Le destinataire propose de répondre à l'expéditeur dont la roadmap n'a pas suivi (card-api à MAKAHO), ce que la 1.4.0 veut éviter (`CLAUDE.md`, "Pas de message de réponse"). Dans l'essai, il le proposait cinq fois sur cinq (Opus et Sonnet), avec la formulation actuelle comme avec "Un message porte une demande, pas une réponse" ou "On ne lui répond donc pas, même quand sa roadmap n'a pas encore suivi". Piste non essayée : qu'il le dise à l'utilisateur plutôt que d'écrire.
   - L'expéditeur lit déjà la suite dans le `CHANGELOG.md` du destinataire (trois sur trois), si celui-ci cite le message. card-api ne citait pas toujours les messages de MAKAHO (ajouté à la main le 3 décembre).
   - Un message que git ne suit pas encore est annoncé de lui-même (trois sur trois), sauf quand le `CLAUDE.md` du projet interdit de signaler les fichiers non suivis (une fois sur deux). Cette interdiction ("Ne JAMAIS signaler un fichier non suivi") est dans card-api, card, card4r, stase et MAKAHO-next. L'utilisateur veut la retirer plutôt que d'y ajouter une exception : un ordre aussi absolu bride le jugement de Claude.
   - Toujours à observer : dépôt sans committer ni toucher au reste, commit sans renommer.
4. Utiliser `kit-worktime` quelques jours (lissage du tableau, noms d'activité, journées sans sessions parallèles), puis le publier dans une version.
5. Les accords de travail mineurs qu'il faut redonner à chaque session (committer, recopier dans l'installation) : où les tenir pour qu'ils durent, sans heurter la consigne de Claude Code de ne committer que sur demande. Le 3 décembre 2026, le classifieur du mode auto a refusé que Claude écrive lui-même un tel accord dans `CLAUDE.local.md` ; c'est donc à l'utilisateur de l'écrire.
6. Les injonctions contradictoires, entre une demande et les fichiers du projet ou entre deux fichiers : Claude s'arrête et le dit franchement, plutôt que de travailler autour et d'empiler. Le `CLAUDE.md` dit qu'une phrase générale sur la franchise ne changeait rien (20 octobre 2026) ; ici le cas est précis. Le 3 décembre, l'utilisateur préfère retirer une consigne qui en contredit une autre plutôt que d'y ajouter une exception, pour revenir au jugement de Claude.

## Plus tard

- Règles optionnelles, que chacun installe ou non, par exemple un détecteur de secrets avant commit. Deux voies, chacune avec un défaut : l'imposer (il contrôlerait Claude) ou le proposer (un outil tiers à installer).
- AGENTS.md, le format commun à plusieurs agents de code. Claude Code lit maintenant un `AGENTS.md` à la place du `CLAUDE.md` (documentation, page *How Claude remembers your project*, relue le 22 octobre 2026).
- Copies d'éditeur des autres fichiers de secrets : `security.json` bloque celles d'un `.env` (`.env~`, `#.env*#`), pas celles de `.Renviron` ni de `~/.pgpass` ou `~/.netrc`. Les ajouter une à une, ou conseiller dans le README de ranger les sauvegardes de l'éditeur dans un dossier interdit à la lecture (fait sur un poste avec Emacs).
