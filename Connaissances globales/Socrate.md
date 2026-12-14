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
- Vault : ce vault (`~/docs/tech`, dans `/home/workshop`), git, sauvegardé sur GitHub en privé (`Tristanux/tech-vault`). Nos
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
- Dossier de travail `/home/workshop` (`terminal.cwd`) : c'est ce qui charge la page commune
  `/home/workshop/AGENTS.md` (Hermes ne lit un `AGENTS.md` que dans le dossier de travail
  ou son dépôt git).
- Plus de questions à choix (QCM) : l'outil `clarify` est retiré des outils de la
  surface `cli` (`hermes tools disable clarify`, 2026-12-14) ; Discord le garde. Socrate
  pose ses questions dans le texte. `agent.clarify_timeout: 0` n'a plus d'effet pour `cli`.
- Pendant qu'il travaille, Entrée glisse mon message sans l'interrompre
  (`display.busy_input_mode: steer`). Bouton OK et Ctrl+Alt+O : plugin `quick-ok`.
- Avatar : le robot jouet (`~/media/socrate/`, CC0).

## Le prompt (`SOUL.md`)

Pas de retouche en cours de conversation : Socrate note ses propositions ici, on les passe
en revue ensemble de temps en temps. Une retouche laisse le prompt aussi court ou plus court.

La page commune à tous les agents ([[Connaissances globales/Working with me|Working with me]]) passe avant : le prompt ne
garde que ce qui est propre à Socrate. Revu le 2026-12-11 : « Court et haut niveau »,
« Vérifie ce que tu affirmes » et « Garde ce qui dure » retirés, couverts par la page.

Revu le 2026-12-14 : « Ne construis pas ce qu'une conversation règle » reformulée (le petit outil
de la machine tient dans la conversation) ; la délégation n'y figure plus, elle relève de la règle 7 de « Working with me ».

À revoir : (rien)
