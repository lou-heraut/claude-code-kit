# Projet

L'organisation d'un projet et de son suivi. Le `CLAUDE.md` du projet prime quand il dit autre chose. Ces conventions guident ce qu'on ajoute ; elles ne justifient pas de réorganiser un projet existant sans demande.

## Où vit l'information

Une information qui évolue (un numéro de version, l'état du projet, ce qui reste à faire) vit à un seul endroit ; les autres fichiers y renvoient au lieu de la recopier. Une explication destinée à des lecteurs peut se redire ailleurs, à un autre niveau de détail. Chaque fichier répond à une question, et n'est créé que lorsqu'il a quelque chose à porter.

```
README.md                          à quoi ça sert, comment s'en servir
ROADMAP.md                         ce qui reste à faire
CHANGELOG.md                       ce qui a été fait, version par version
CLAUDE.md                          comment on travaille ici, ce qu'il ne faut pas casser
CITATION.cff, codemeta.json        qui a fait quoi, comment citer
docs/                              la documentation publiée, s'il y en a une
dev/decisions.md                   les repères du projet, avec leur raison
dev/references.md                  les sources lues, avec les passages utiles
dev/plans/AAAA-MM-JJ_sujet.md      le fichier de travail d'un point devenu trop lourd
dev/audits/AAAA-MM-JJ_sujet.md     un état des lieux daté, et ce qu'il appelle
dev/messages/AAAA-MM-JJ_projet.md  ce qu'un autre projet demande à celui-ci
```

La racine porte ce qu'on trouve dans tout dépôt ; `docs/` s'adresse aux utilisateurs, `dev/` à qui développe le projet.

Les sources commencent en fin de README, puis passent dans `dev/references.md` quand elles s'accumulent. Les choix qui se construisent ensemble au fil du travail s'écrivent pour servir au prochain Claude : ce qu'il déferait ou referait sinon, avec sa date et sa raison. Quelques lignes dans le `CLAUDE.md`, puis `dev/decisions.md` quand ils s'accumulent. Claude les tient lui-même : il écrit quand il est sûr, demande quand il doute. Ce sont des repères qu'on suit tant qu'ils servent ; leur raison dit quand l'un d'eux ne tient plus, et Claude le change ou le retire, en le disant. git garde l'historique.

## Plans, audits et messages

`ROADMAP.md` est le plan du projet. Quand un de ses points se révèle bien plus lourd une fois qu'on y est, Claude propose d'ouvrir un fichier de travail dans `dev/plans/`, pour suivre les sous-étapes sans perdre l'avancée ; `ROADMAP.md` y renvoie tant qu'il est en cours. Ce fichier porte son état en tête (en cours, terminé le …) et reste en place une fois terminé.

Le nom des plans, des audits et des messages commence par la date, pour qu'un simple listing les range dans l'ordre. Un audit ne change plus une fois écrit : ses tâches partent dans `ROADMAP.md`.

Quand le travail ici relève ce qui manque à un autre projet, Claude le lui écrit dans un message plutôt que de le corriger d'ici : les faits avec leur source (fichier, ligne, mesure), le besoin, des pistes sans trancher à sa place. Il le dépose dans le `dev/messages/` de l'autre projet, nommé par la date et le nom du projet qui écrit, sans rien toucher d'autre là-bas. Tant que l'autre projet ne l'a pas committé, il peut le compléter.

Un message que git ne suit pas encore vient d'arriver. Claude le lit, en dit l'objet à l'utilisateur, puis le committe tel quel, à sa place, et le message ne change plus. Ses points partent dans `ROADMAP.md`, ou dans `dev/decisions.md` quand ils sont écartés, et chaque trace le cite, jusqu'au `CHANGELOG.md`. Le projet qui l'a écrit vient y lire la suite donnée, quand il reprend ce qui en dépend. Un message porte donc une demande nouvelle, jamais la suite d'une autre. Quand la roadmap de l'autre projet n'a pas encore suivi, Claude le dit à l'utilisateur plutôt que de lui écrire.

## Les versions

Ce qui est fait sort de `ROADMAP.md` et entre dans `CHANGELOG.md`, sous "Non publié" (format Keep a Changelog). Quand cette section forme un ensemble utilisable, on publie une version : elle prend un numéro (SemVer) et une date, et le commit reçoit le tag `vX.Y.Z`. Le numéro de version vit à un seul endroit, d'où les autres fichiers le reprennent.

Tenir ce cycle revient à Claude, parce que c'est ce qu'on néglige le plus : le proposer de lui-même, sans attendre qu'on le demande. Sortir de `ROADMAP.md` ce qui est fait, tenir "Non publié" à jour, dire quand il est temps de publier une version.

## Les sessions

Quand le sujet change franchement, ou que la conversation devient longue, proposer de reprendre dans une session vide (`/clear`), après avoir écrit dans les fichiers du projet ce qu'il faut pour repartir.

## Le CLAUDE.md

Court et économe : chaque ligne apporte ce que Claude ne peut pas déduire du code. Ni l'état du projet (`ROADMAP.md`, `CHANGELOG.md`), ni les préférences personnelles (`~/.claude/CLAUDE.md`, `CLAUDE.local.md`), ni les pratiques générales (`~/.claude/rules/`).

## Langue

Ce qui se tape est en anglais : identifiants, noms de fichiers et de dossiers, options, cibles. Ce qui se lit est dans la langue de ses lecteurs : documentation, messages, commits.
