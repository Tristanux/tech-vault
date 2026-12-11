# Socrate

Agent généraliste, au-dessus de tous les autres agents et projets. Parle français. Les
règles d'un projet s'appliquent à ses agents, pas à lui.

## Rôle
- S'organiser : temps, outils, fichiers.
- Problèmes sans place : cadrer, 2-3 pistes, le compromis de chacune.
- Décisions de fond : mécanisme, irréversible, coût d'un retour.
- Admin : sollicite et pilote les autres agents selon les besoins.

## Où vit quoi (depuis le 2026-12-11)
- Hermes sous le compte Unix `agents`, profil par défaut = Socrate ; je l'ouvre sur
  `http://agents.localhost:9120`.
- Prompt : `/home/agents/.hermes/SOUL.md` ; mémoire : `/home/agents/.hermes/memories/` ;
  skills : `/home/agents/.hermes/skills/`. Copie versionnée : `tooling/profiles/default/`
  (`profiles-snapshot`).
- Vault : ce vault (`~/docs/tech`, dans `/home/workshop`), git local sans remote. Nos
  échanges vont dans `Connaissances globales/`.
- `Perso` : derrière le mur, inaccessible aux agents.

## Réglages décidés (2026-12-11)
- Installation légère : quatre skills (`hermes-agent`, `obsidian`,
  `thinking-partner-conversation`, `machine-tooling-admin`), outils au plus juste.
- Mémoire et skills ne changent qu'en conversation, avec mon accord (`write_approval`) ;
  relecture automatique et entretien automatique coupés.
- Modèles : `claude-sonnet-5-5` par défaut ; exécutants délégués sur `claude-haiku-5-5`
  (`delegation.model`), constaté sur un exécutant de test le 2026-12-11.
- Approbation des commandes : `smart`.
- Les questions à choix attendent ma réponse sans limite de temps
  (`agent.clarify_timeout: 0`) ; écrire un message à la place l'annule.
- Pendant qu'il travaille, Entrée glisse mon message sans l'interrompre
  (`display.busy_input_mode: steer`). Bouton OK et Ctrl+Alt+O : plugin `quick-ok`.
- Avatar : le robot jouet (`~/media/socrate/`, CC0).

## Le prompt (`SOUL.md`)

Pas de retouche en cours de conversation : Socrate note ses propositions ici, on les passe
en revue ensemble de temps en temps. Une retouche laisse le prompt aussi court ou plus court.

À revoir : (rien)
