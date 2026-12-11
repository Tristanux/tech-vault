# Harnesses
## Hermes

[Source](https://hermes-agent.nousresearch.com/).

Sympa, joli, plein de fonctionnalités, mais assez lourd !
Contexte de base 10k, il utilise souvent des outils, dès les premiers prompts on atteint vite les 30k tokens.
## Pi
[Source.](https://pi.dev/)
Agent léger, auto-configurable, orienté code, avec un contexte de base concis et un cœur minimal.
Il a juste ce qu'il lui faut pour faire son travail, il se connait lui même donc on peut le spécialiser facilement en lui demandant.

```ad-warning
title: 0 Sécurité
Pour power user !

L'agent ne demandera pas de confirmation avant de faire des opérations, toujours travailler dans un environnement maîtrisé.
```

### Hiérarchie prompts
#### 1. SYSTEM.md (Remplacement)


- **Usage :** Remplace complètement le prompt système par défaut.
- **Priorité :** Le fichier spécifique au projet (`.pi/SYSTEM.md`) prime sur le fichier global (`~/.pi/agent/SYSTEM.md`).
- **Cas d'usage :** Changer radicalement la personnalité de l'agent ou imposer des règles de comportement strictes (ex: "Tu es un expert en sécurité", "Réponds toujours en une seule phrase").
#### 2. APPEND_SYSTEM.md (Ajout)

- **Usage :** Ajoute des instructions à la fin du prompt système existant sans le remplacer.
- **Priorité :** Peut être global ou local.
- **Cas d'usage :** Ajouter des préférences spécifiques tout en gardant le comportement de base de Pi (ex: "Utilise toujours TypeScript", "Privilégie les composants fonctionnels").

#### 3. AGENTS.md / CLAUDE.md (Contexte)

- **Usage :** Fournit des informations spécifiques au projet (connaissances).
- **Contenu :** Stack technique, architecture, conventions de nommage, faits spécifiques au projet.
- **Cas d'usage :** Expliquer à l'agent *ce qu'il doit savoir* sur le code actuel (ex: "Nous utilisons Next.js 14", "Le dossier `/services` contient la logique métier").
#### 4. Résumé des différences clés

| Caractéristique | System Prompt (`SYSTEM.md`)                       | Context Files (`AGENTS.md`)                        |
| --------------- | ------------------------------------------------- | -------------------------------------------------- |
| **Rôle**        | **Comportemental**                                | **Informatif**                                     |
| **Question**    | **Qui** est l'agent et **Comment** doit-il agir ? | **Quoi** doit l'agent savoir sur ce projet ?       |
| **Focus**       | Personnalité, règles, style, contraintes.         | Stack technique, architecture, faits, conventions. |
| **Analogie**    | La **fiche de poste** de l'agent.                 | Le **manuel de projet** de l'agent.                |

1. **Projet spécifique (`.pi/SYSTEM.md`)** : Remplace tout.
2. **Global (`~/.pi/agent/SYSTEM.md`)** : Remplace le prompt par défaut si aucun fichier projet n'existe.
3. **APPEND_SYSTEM** : S'ajoutent à la fin du prompt actif.
4. **Contexte (`AGENTS.md`)** : S'ajoute pour donner les faits du projet.

# Oh My Pi

Fork visant à compléter les lacunes de Pi, [voir le projet](https://github.com/can1357/oh-my-pi).
L'intérêt de Pi est qu'il est simple, léger et donc on a le contrôle de l'outil... Rajouter tout ça ne va pas à l'encontre du design ?

# Skills

Les agent skills sont une manière de formaliser des actions spécifiques composables, sous la forme de morceaux de prompts décrivant une tâche spécifique.
On peut récupérer des skills existantes faites par d'autres, ou créer les siennes quand on a identifié une tâche/workflow efficace qu'on veut pouvoir répéter. 

Concept et spécification : https://agentskills.io/
Librairie et outil d'installation : https://www.skills.sh/
Installation : `npx skills add <owner/repo>`

```ad-attention
title: Sécurité
Toujours lire les skills qu'on télécharge sur internet !
L'auteur pourrait être malicieux et injecter un prompt terrible. Les agents ayant beaucoup de droits et peu de limites, c'est un vecteur d'attaque très puissant.
```

Bonne bibliothèque de skills : https://github.com/mattpocock/skills
`npx skills add mattpocock/skills`


**Les Metadata des skills chargées dans le contexte tout le temps**, pour que l'agent sache ce qu'il peut utiliser. Ce n'est pas comme des libraries qui restent inertes et n'impactent pas les perfs tant qu'on ne les appelle pas, il faut avoir le minimum possible de skills disponibles. Donc limiter au maximum les skills globales, rester au niveau projet pour ne pas polluer, et ne garder que ce qui est utile !

La description est la première chose que lit l'agent, et qu'il garde dans le contexte du modèle, elle doit expliciter quand et pourquoi l'utiliser, **PAS le détail de ce qu'elle fait** ! S'il y a une raison de l'utiliser, toute la skill sera chargée, avec toutes les infos nécessaires contenues dedans.

# Sandbox

**Les agents sont puissants parce qu'ils peuvent utiliser des outils, pour se faire il est nécessaire qu'ils aient accès au système, donc danger !**
Dans le doute, il vaut mieux se mettre dans une sandbox, dans laquelle l'agent n'aura accès que ce à quoi il a besoin pour travailler.

## VM

L'option la plus sécurisée, mais lourd en ressources et chiant à maintenir.
Docker a un nouveau produit prévu pour faire des mini VMs dans ce but, [Docker Sandboxes](https://docs.docker.com/ai/sandboxes/), malheureusement c'est pas encore mûr, j'ai pas réussi à le faire fonctionner sur Fedora.

## Docker

Ça a l'air évident mais c'est pas si pratique en réalité...
L'utilisation ordinaire de Docker est de travailler sur son host, puis de build son container avec son code source copié ses dépendances pour déployer et faire fonctionner.
On exécute des choses à l'intérieur du container (CMD, docker exec), on ouvre une console pour faire des tests, mais on code généralement sur son IDE depuis l'extérieur.

Là on veut que l'agent écrive depuis l'intérieur du container sans avoir accès au reste et sans être root (c'est tout l'intérêt de la sandbox), et simultanément on veut que l'humain puisse écrire avec son IDE et son user normal. Ça pose des soucis d'accès et de permissions.
En bricolant avec des binds pour échanger des données, plus des extensions pour remote son IDE (VS Code "Devcontainers"), [on peut y arriver](https://www.youtube.com/watch?v=SDa3v4Quj7Y).

On pourrait imaginer un container pour chaque projet avec son agent intégré ? Comme une dépendance de dev. Ou alors un container "agent" global, qui accède à tous les projets ?
Et si on veut que l'agent utilise Docker pour travailler, ce qui arrive vite...  Il faut faire du docker in docker, ce qui rajoute une potentielle couche de complexité.

Bref c'est c'est inconfortable, il faut tout faire dans le container, dont le user doit être root par défaut, c'est pas si sécurisé que ça en fait.

## Namespace avec bwrap

Une meilleure solution est de créer une un namespace [non privilégié avec bwrap](https://blog.senko.net/sandboxing-ai-agents-in-linux), qui est un outil explicitement fait pour ça.
Tout ce qui est fait dans le namespace est fait par le user normal, il ne peut pas avoir d'accès root by design, on lui donne accès à ce dont il a besoin pour fonctionner uniquement : programmes et conf système en read-only; agent, cache et projet en écriture.

Avec cette méthode on peut à la fois contrôler finement les accès, utiliser docker, n'importe quel agent harness ou autre programme à l'intérieur, tout sera fait comme si mon user normal l'avait fait.

Inconvénients : 
- Jamais d'accès root, tout ce qui demande un sudo ne pourra pas fonctionner, il faudra le faire de l'extérieur (ce qui est pas plus mal au fond)
- La commande est très verbeuse. Pour un raison inconnue, il faut bind des répertoires précis pour qu'ils soient bien intégrés. Par exemple bind tout "/etc" ne fonctionne pas, il faut cibler plein de configs individuelles.

```bash
/usr/bin/bwrap \
    --tmpfs /tmp \
    --dev /dev \
    --proc /proc \
    --hostname sandboxia --unshare-uts \
    --ro-bind /bin /bin \
    --ro-bind /lib /lib \
    --ro-bind /lib64 /lib64 \
    --ro-bind /usr/bin /usr/bin \
    --ro-bind /usr/lib /usr/lib \
    --ro-bind /usr/local/bin /usr/local/bin \
    --ro-bind /usr/local/lib /usr/local/lib \
    --ro-bind /etc/resolv.conf /etc/resolv.conf \
    --ro-bind /etc/pki /etc/pki \
    --ro-bind /etc/hosts /etc/hosts \
    [...]
    --ro-bind /usr/share/terminfo /usr/share/terminfo \
    --ro-bind /usr/share/zoneinfo /usr/share/zoneinfo \
    --ro-bind $HOME/.bashrc $HOME/.bashrc \
    --ro-bind $HOME/.bash_profile $HOME/.bash_profile \
    --ro-bind $HOME/.local $HOME/.local \
    --bind $HOME/.hermes $HOME/.hermes \
    --bind $HOME/.cache $HOME/.cache \
    --bind "$PWD" "$PWD" \
    /usr/bin/bash
```
