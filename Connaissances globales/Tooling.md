# Tooling

L'outillage de base de la machine, au-dessus des projets. Un projet s'en sert, il ne le
contient pas.

**Qui gère quoi :** Socrate gère ce qui vaut pour toute la machine (installation de Hermes,
voix, plugins, sauvegardes des profils). Chaque projet gère ses profils : prompts,
skills, modèles, réglages propres. La sauvegarde suit leurs changements, elle ne les
possède pas.

## Qui tourne où

- **Le compte `agents`** fait tourner Hermes, tous les agents et toute la voix. Il n'a
  pas `sudo`.
- **Mon compte `tle`** ne garde que le navigateur et mes fichiers ; il est fermé aux
  agents, comme les disques de `/mnt` et le vault Perso.
- **Le dossier commun `/home/workshop`** (groupe `workshop`) contient `projects`, `docs`
  et `media`, aux mêmes chemins des deux côtés (`~/projects`, `~/docs`, `~/media`).
- **J'ouvre Hermes** dans le navigateur sur `http://agents.localhost:9120`, avec mon mot
  de passe. Raison du nom : sur une adresse `127.0.0.1` seule, Hermes n'accepte que des
  liens à usage unique ouverts par un navigateur de son propre compte.

## Le mur en pratique (décidé, 2026-12-11)

- Fermés aux agents, en plus de ma home : le vault Perso et les disques de `/mnt`
  (`storage`, `windows`, `winapps`, `fedora2`). Raison : un agent qui peut modifier un
  programme que je lance franchit le mur par moi.
- Ce qui demande root ou ma home : Socrate prépare une commande ou un script, je le lance ;
  ou je lui donne le fichier (chat ou dossier commun). Pas de dossier ouvert
  temporairement, pas de Socrate sous mon compte.
- Les secrets : posés par moi. Ceux des anciens profils (YouTube) attendent leur
  reconstruction dans `/home/agents/old-hermes-secrets`.
- L'ancienne installation (sous `tle`) est supprimée ; ses données brutes, sans secrets,
  sont dans `/home/agents/archive/`.
- Je vois et modifie la home des agents depuis la mienne : `~/agents`, un miroir `bindfs`
  (ligne dans `/etc/fstab`). Ce que j'y crée appartient à `agents` ; le mur ne s'ouvre que
  dans ce sens.
- Porte extérieure : le bot Discord « Socrate », en messages privés, limité à mon
  identifiant et aux outils web, images et questions (`platform_toolsets.discord`), sans
  accès à la machine. Marche tant que le PC est allumé.

## Ce que c'est

- **Hermes** : la plateforme des agents, installée depuis git sous `agents`
  (`~/.hermes/hermes-agent`), à une version figée, avec un seul patch local (le micro).
- **La voix**, entièrement locale :
  - dictée : whisper.cpp, sur le GPU ;
  - réponses parlées : Kokoro pour l'anglais (GPU), Phonon pour le français (processeur,
    voix Arnaud pour Socrate). Phonon passe par un compte Hugging Face.
- **Les profils Hermes** : un agent par profil, chacun avec ses réglages et son prompt.
- **Kdenlive** : le montage vidéo, figé lui aussi.

## Où ça vit

| quoi | où |
|---|---|
| sources de l'outillage (scripts, services, patch, plugin, réglages des profils, versions) | `~/projects/tooling`, repo git privé sans distant |
| ce qui tourne | sous `agents` : `~/tools/` (liens vers le repo, binaires et modèles), `~/.config/systemd/user/` |
| secrets | le `.env` du profil, posés par moi, jamais dans le repo |
| outils propres à un projet | `<projet>/tools/` |

Point d'entrée : `~/projects/tooling/README.md`.

**Convention :** tout nouveau projet range ses outils internes dans `tools/` à sa racine.
`~/tools` reste celui de la machine ; le `tools/` d'un projet se lit depuis le projet.

## Gérer en développeur

**Principe : rien ne bouge tout seul.** Chaque version est figée dans `versions.lock`
et `locks/`. Kdenlive est bloqué contre `flatpak update`, les plugins ne se mettent pas
à jour seuls, et Hermes n'avance que par `hermes-update`. Mémoire et skills des agents ne
changent que sur demande, avec mon accord.

**Faire évoluer**, une chose à la fois :
1. Changer une version ou un script dans le repo.
2. Reconstruire la pièce concernée (`build_whisper.sh`, `build_kokoro_venv.sh`,
   `install`), sous `agents`.
3. Vérifier avec `voice-check` et `versions-check`.
4. Figer l'état (`versions-check --record`, `profiles-snapshot`), puis commit.

**En cas de problème** : `versions-check` dit ce qui a bougé, `git log` donne le dernier
état bon. On revient en arrière avec `git revert`, puis on reconstruit la pièce.

**Nouvelle machine** : tout se reconstruit depuis le repo, comptes compris ; la marche à
suivre est dans le README. Le déroulé de la première fois :
[[Archives/Mise en œuvre, étape 1 le mur|Mise en œuvre, étape 1 : le mur]].

## Pièges connus

- Construire whisper.cpp avec tous les cœurs sature la mémoire : 2 tâches en parallèle
  (`BUILD_JOBS=2`).
- Un agent ne peut pas redémarrer son propre gateway : `hermes-update` et les
  redémarrages se lancent depuis un terminal, sous `agents`. La conversation en cours
  reprend ensuite d'elle-même.
- `sudo -iu agents` ne fournit pas la session dont `systemctl --user` a besoin : exporter
  `XDG_RUNTIME_DIR` et `DBUS_SESSION_BUS_ADDRESS` (voir le README).
- **Veille** : `hermes-sleep-guard` bloque la mise en veille pendant un tour, un sous-agent
  ou une tâche de fond, et la relâche sinon. Le verrou a besoin de la règle polkit
  (`polkit/`, à poser en root : `./install` affiche la commande). Journal : `sudo -iu agents
  journalctl --user -u hermes-sleep-guard`.
- Les routines planifiées (cron) ne sont pas vérifiées : le relecteur pense qu'elles
  prennent un bail de tour, à confirmer par un vrai run avant de les compter.
- **Délégation et modèle** : `delegate_task` n'a pas de paramètre modèle, il prend celui de la config
  (`delegation.model`, ici Haiku). Le plugin officiel `advanced-delegation` (mode `model_map`) ajoute des routes
  nommées visibles de tout agent : `fast` (Haiku, par défaut) et `deep` (Opus 5.5, effort medium). Testé le
  2026-12-14 : un sous-agent Opus est bien parti. Configuré pour le profil `default` seulement (`hermes plugins`,
  puis `~/.hermes/plugins/advanced-delegation`) ; les profils de projets ne l'ont pas.
