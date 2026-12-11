# Tooling

L'outillage de base de la machine, au-dessus des projets. Un projet s'en sert, il ne le
contient pas.

**Qui gère quoi :** Poto gère ce qui vaut pour toute la machine (installation de Hermes,
voix, plugins, sauvegardes des profils). Chaque projet gère ses profils : prompts,
skills, modèles, réglages propres (pour YouTube, l'architecte). La sauvegarde suit leurs
changements, elle ne les possède pas.

## Ce que c'est

- **Hermes** : la plateforme des agents, installée depuis git dans `~/.hermes/hermes-agent`,
  avec un seul patch local (le micro de l'app desktop).
- **La voix**, entièrement locale :
  - dictée : whisper.cpp, sur le GPU ;
  - réponses parlées : Kokoro pour l'anglais (GPU), Phonon pour le français (processeur,
    voix Arnaud pour Poto). Phonon passe par un compte Hugging Face.
- **Les profils Hermes** : un agent par profil, chacun avec ses réglages et son prompt.
- **Kdenlive** : le montage, utilisé par le projet YouTube.

## Où ça vit

| quoi | où |
|---|---|
| sources de l'outillage (scripts, services, patch, plugin, réglages des profils, versions) | `~/projects/tooling`, repo git privé sans distant |
| ce qui tourne | `~/tools/` (liens vers le repo, binaires et modèles construits), `~/.config/systemd/user/` |
| secrets | le `.env` de chaque profil, jamais dans le repo |
| outils propres à un projet | `<projet>/tools/` (exception : le repo YouTube actuel garde `host/`) |

Point d'entrée : `~/projects/tooling/README.md`.

**Convention :** tout nouveau projet range ses outils internes dans `tools/` à sa racine.
`~/tools` reste celui de la machine ; le `tools/` d'un projet se lit depuis le projet.

## Gérer en développeur

**Principe : rien ne bouge tout seul.** Chaque version est figée dans `versions.lock`
et `locks/`. Kdenlive est bloqué contre `flatpak update`, les plugins ne se mettent pas
à jour seuls, et Hermes n'avance que par `hermes-update`.

**Faire évoluer**, une chose à la fois :
1. Changer une version ou un script dans le repo.
2. Reconstruire la pièce concernée (`build_whisper.sh`, `build_kokoro_venv.sh`,
   `install`).
3. Vérifier avec `voice-check` et `versions-check`.
4. Figer l'état (`versions-check --record`, `profiles-snapshot`), puis commit.

**En cas de problème** : `versions-check` dit ce qui a bougé, `git log` donne le dernier
état bon. On revient en arrière avec `git revert`, puis on reconstruit la pièce.

**Nouvelle machine** : tout se reconstruit depuis le repo, la marche à suivre est dans le
README.

## Les agents

Les agents du projet YouTube sont renvoyés vers `~/projects/tooling` par leur `AGENTS.md`.
La demande est en attente chez l'architecte (rapport du 2026-12-11).

## Pièges connus

- Construire whisper.cpp avec tous les cœurs sature la mémoire : 4 tâches en parallèle
  au plus (`BUILD_JOBS`).
- `hermes-update` redémarre le gateway, ce qui coupe les conversations : le lancer
  depuis un terminal normal.
