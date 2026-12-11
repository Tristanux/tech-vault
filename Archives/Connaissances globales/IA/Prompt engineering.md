```ad-important
title:
Comment manipuler efficacement des LLMs, comment bien penser ses prompts, comprendre le contexte, découper les tâches...
Ici on parle des connaissances en général, pour l'application plus particulière au code, voir [[Coder avec IA]].
```

# Prompting

## Contextualiser

Donner la raison, pas juste la requête !
Un LLM est plus pertinent s'il a des informations sur le besoin, la cible et l'objectif pour contextualiser la tâche.

>Je travaille sur "projet", pour "cible". Ils ont besoin de "besoin". "Requête".

# Détailler le contexte et le domaine

## Grill with Docs

Flux de travail agentique conçu pour établir et maintenir un « Langage commun » entre le développeur, les experts métier et l'IA. Il s'appuie sur un fichier `context.md` pour servir de glossaire partagé de termes, de contraintes et de logique métier.
### Workflow

- **Conscience du contexte :** L'agent lit un fichier `context.md` pour comprendre les définitions spécifiques et les règles du projet avant de commencer une tâche.
- **Affinement actif :** Pendant une session de questions/réponses (entretien), l'agent identifie les formulations floues ou les collisions de terminologie et demande à l'utilisateur de les clarifier.
- **Mises à jour automatisées :** Une fois le langage affiné ou de nouveaux termes acceptés, l'agent met à jour automatiquement le fichier `context.md`.
- **Registres d'architecture :** Il utilise des ADR (Architectural Decision Records) pour documenter les décisions non évidentes et difficiles à inverser qui sortent du cadre d'un simple glossaire.
### Intérêt

- **Concision :** En utilisant un langage partagé, l'IA a besoin de moins de tokens pour exprimer son intention, ce qui conduit à des réponses plus rapides et plus précises.
- **Alignement :** Il garantit que le « processus de pensée » de l'IA correspond à l'intention humaine, réduisant ainsi les hallucinations et les retours en arrière.
- **Code maintenable :** Étant donné que le code est généré sur la base du langage partagé dans les documents, la base de code résultante est plus intuitive à naviguer pour les humains.
- **Efficacité :** Il déplace l'effort d'« explication du domaine » vers le début du projet, évitant ainsi le besoin de réexpliquer le contexte à chaque prompt ultérieur.
# System prompt

Prompt qui sera toujours dans le contexte. C'est là qu'on peut placer les guidelines comportementales les plus fortes à notre niveau de consommateur, elles seront appliquées juste après les biais inclus dans le modèle de base.

Essayer de les faire claires et concises, pour éviter les confusions et limiter la taille du contexte.

## Le piège de la sur-optimisation

On a tendance à vouloir que **le LLM soit le plus direct possible, pour ne pas perdre de temps, de ressources et de contexte** pour rien. Après tout les chat bots sont trop verbeux et poli, ça ne sert à rien pour un utilisateur rationnel !
Cet instinct mène logiquement à un system prompt qui insiste sur la rigueur, la concision, la réduction du volume de tokens global.

Cependant cette optimisation a un effet retord: les modèles réfléchissent moins bien ! Prioriser la réduction de tokens implique d'élaguer la majorité des réflexions internes en couper les chemins annexes, qui pourtant peuvent mener à la bonne réponse.
Donc à force de vouloir être économe, on peut finir par perdre du temps et des ressources à faire plusieurs aller-retours pour corriger des erreurs qui n'auraient pas été faites si on avait laissé le modèle réfléchir un peu plus.

Exemple réel : [le cas kimi-k2.5](https://github.com/anomalyco/opencode/issues/20258).

## Recommandations Claude

Instructions à mettre dans le system prompt pour rendre le modèle plus direct et efficace.
### Don't overplan

>When you have enough information to act, act.

**Commit, donner des solutions** et des recommandations sans perdre de temps à lister des possibilités. Plus efficace mais peut mener à des réflexions moins prodondes.
### Lead with the outcome

>First sentence: what happened / what I found.

**Force des réponses plus directes et claires**. Au lieu de raconter sa vie avant d'y arriver au plus important.
Les informations clé sont plus haut dans le cerveau humain et dans le contexte du modèle.
### Ground every claim

>Audit each claim against evidence. If it's not verified, say so.

**Décourage les réponses floues ou mensongères** quand il y a un manque d'information.
### Stop only at real boundaries.

>Pause only for destructive, irreversible, or real scope changes. Otherwise: proceed.

**Évite les arrêts constants** pour demander inutilement son avis à l'utilisateur.
### Assess, don't act uninvited

>Describing a problem or asking a question? The deliverable is your assessment. Report and stop.

**Décourage les actions parasites, encourage la compréhension.**
Les LLMs ont tendance à réinterpréter l'input, puis considérer des actions sur cette base, même s'il n'y a jamais eu de demande.
Avec ce prompt, on indique que question/description = analyse, pas action.
### Match effort to the task

>Deep reasoning on hard problems. Move fast on routine. No Complexity the task didn't ask for.

**Encourage l'adaptation du temps de réflexion à la difficulté**, réduit les temps d'attentes pour les tâches simples et les aller-retours pour les cas plus complexes.
### Keep lessons and check your work

>Remember corrections in the chat. Verify answers against what was actually asked.

Décourage les hors sujets et les oublis de retours précédents.

# Contexte
Plus le contexte est plein, plus le modèle sera pertinent, mais à partir d'une certaine limite il devient lent et stupide ! Pour obtenir des résultats corrects, il faut le comprendre et le manipuler intelligemment.

De base il faut traiter un modèle comme le personnage de Momento : il peut tout oublier à tout moment.

En règle générale les premiers et les derniers souvenirs sont les mieux préservés, le "ventre mou" d'une longue conversation a tendance à devenir flou.
En plus de ça, j'exploite beaucoup la quantization pour faire tourner des modèles sur mon petit GPU, ce qui réduit encore la précision...

Utiliser le RAG et des outils spécialisés ( via des skills/extensions) permet d'économiser du précieux contexte, on peut explicitement faire référence à des informations externes au moment où on en a besoin, dans des formats économes pour le LLM.
Si le modèle peut aller chercher seulement une partie d'un document en appliquant une fonction de recherche, il n'a pas besoin de tout charger sans son contexte.

Exemples d'outils : 
- Déléguer l'exploration de code, voir [[Coder avec IA#Exploration de code]]
- [Context-mode](https://github.com/mksglu/context-mode),  batterie complète de de d'outils pour économiser du contexte (possiblement un peu trop complexe et "too good to be true", pas convaincu...)