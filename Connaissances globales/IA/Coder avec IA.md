
```ad-note
collapse: open
title: 
Je veux savoir exploiter intelligemment les LLMs pour développer, pas de vibe coding à la noix, surtout pad demander "fait des tucs" et avoir un résultat médiocre.
Ici je note mes expériences, apprentissages et bonnes pratiques.
```
# Outils IA = code

```ad-summary
title: TL;DR;
Prompt => spec technique détaillée, structurée, stateful
Pour qu'un LLM puisse travailler de manière déterministe, comme du code.
Ces prompts détaillés peuvent être packagées en [[Agents#Skills|Skills]].
 
On précise input, outputs, état attendu, on exploite des formats structurés et concis bien compris par les machines :json, yaml, md.

Il vaut mieux pré-générer un plan très cadré que de laisser le LLM explorer seul, appeler plein d'outils inutiles et s'embrouiller dans son contexe.
```

Source : https://mariozechner.at/posts/2025-06-02-prompts-are-code/

Utiliser un exemple qui montre bien la philosophie du *prompt as code* : traiter le LLM comme un ordinateur très haut niveau, on le cadre de manière structurée et stateful, pour obtenir des résultats prévisibles.

**Tâche : simplifier la review des derniers changements d'un projet.**
## Version nulle
*"'Fais moi une review des derniers changements du projet".*

L'agent va faire son plan, chercher bons les outils, enchaîner des appels, explorer toute la base de code, se tromper, réessayer, son contexte grossi et le bordel arrive vite.

Résultats incohérents, aléatoires, lents, tout le monde est perdu dans un contexte trop étendu.

## Version maligne
On prépare un prompt déterministe pour faire un plan propre et structuré, avec des outils spécialisés, découpé par unité de travail, dans ce cas par fichier.

- Un script fait les opérations git (pull, diff), liste les fichiers modifiés pertinents, range par ordre de criticité selon les caractéristiques du projet etc. et output un plan propre en json, avec un état indiquant quel fichier a déjà été traité.
- On prépare les outils nécessaires pour le travail de l'agent, qui peuvent être de simples lignes de commandes, ou d'autres scripts plus complexes si besoin.
- On prépare des fichiers de précision contextuelle pour référence

Puis dans le prompt on "code" le workflow comme un programme très haut niveau, en précisant quel outil et comment l'utiliser à chaque étape avec des buts précis et testables. On explicite les structures de contrôle, conditions, boucles, erreurs.
- Utiliser le plan json, expliciter sa structure et les commandes (ex : jq) pour le manipuler
- Comment garder la trace de ce qu'il a fait
- Quoi input et comment
- Quoi output et comment
- Quoi se rappeler pour la suite
- Conditions d'échec
- Quand et quoi demander à l'utilisateur
- Quand faire preuve de raisonnement critique et quand appliquer simplement
- Quels fichiers supplémentaire aller lire pour référence (ou créer s'ils n'existent pas déjà)

Ce travail préparatoire évite de gonfler le contexte du modèle, il a ce qu'il lui faut clairement hiérarchisé, il peut naviguer efficacement dans le plan, sait garder la progression pour reprendre plus tard avec un contexte frais, sait quels outils utiliser, quoi faire dans quel ordre.
Plus on est détaillé, précis, plus c'est efficace.

Et bien évidemment que tout ça peut être créé en collaboration avec le modèle de manière itérative ! Le prompt devient un programme qui évolue avec le temps.

Résultats déterministes, contexte ciblé, efficace, tracé.

# Approche itérative

```ad-summary
title: TL;DR;
**Éviter de laisser un LLM réaliser des tâches très complexes en un giga prompt** avec plein d'étapes : 
  - seuls les modèles extremement puissants y arrivent, et encore pas toujours
  - le contexte s'empoisonne avec les mauvaises décisions précédentes
  - les MoE sont particlièrement sensibles à ça 
  - pas de contrôle ni de compréhension humaine
```

Source : https://www.youtube.com/watch?v=0enQ2yRY18g

Les LLMs, surtout s'ils sont petits, peuvent facilement s'embrouiller dans leur contexte et produire des mauvais résultats. Le meilleur moyen d'éviter ça est de 
# Établir un lexique

https://www.youtube.com/watch?v=6BB6exR8Zd8

# Déléguer

Donner tout le travail à un modèle sans aucune distinction est  un énorme gâchis de ressources, les tâches stupides et répétitives peuvent être déléguées à un système plus  efficace. C'est tout particulièrement impactant quand on utilise un modèle puissant, donc gourmand en énergie et cher en $.
Cas d'écoles : explorer le code, lire des  fichiers simples, exécuter des commandes basiques.

Utiliser des programmes spécialisés, ou des modèles locaux si on a besoin d'intelligence pour économiser le travail du gros LLM.
## Exploration de code

### FastContext

[Ce modèle](https://huggingface.co/microsoft/FastContext-1.0-4B-RL) promet d’être spécialisé dans l'exploration de repository, son role est de parcourir le code avec des outils `READ`, `GLOB` et `GREP` pour remonter efficacement les infos pertinentes au modèle principal.
Le constat de départ est qu'une énorme part de la consommation (à peu près la moité) de tokens des agents de code se fait pendant la fouille la base de code. L'agent utilise constamment ses ressources à traverser le repo et surcharger son contexte, pour trouver les bons fichiers, les bonnes fonctions, modules, configs etc. qu'il doit prendre en compte dans son travail.
La réponse : un petit modèle spécialisé qui absorbe toutes ces opérations, remonte les paths, globs, numéros de lignes pertinentes. Le modèle principal garde un contexte plus léger, peut se concentrer sur la réflexion.

**Setup Pi**

Avec l'extension sous agents : https://pi.dev/packages/pi-subagents
- Configurer l'agent "scout" pour qu'il utilise le modèle spécialisé
```json
{
  "subagents": {
    "agentOverrides": {
      "scout": {
        "model": "anthropic/claude-sonnet-4",
        "thinking": "high",
        "fallbackModels": ["openai/gpt-5-mini"]
      }
    }
  }
}
```

- Demander à l'agent principal de déléguer exploration la code base au scout
	- Dans les prompts individuel explicites
	- Dans le AGENTS.md du projet ou APPEND_SYSTEM.md pour global ?

### Indexation de codebase

Programme dont le but est d'indexer le code dans un graphe, puis d'exposer des outils sur lesquels le modèle va pouvoir s'appuyer pour l'explorer quasi-instantanément, et ainsi récupérer des infos sur le code extrêmement efficacement.

Potentielle économie colossale de temps et de tokens.
* [Codegraph](https://colbymchenry.github.io/codegraph/)
	* [Extension pi](https://pi.dev/packages/@vndv/pi-codegraph)
* [Codebase Memory](http://deusdata.github.io/codebase-memory-mcp/)
* [GitNexus](https://gitnexus.homes/)
* [Graffiti](https://github.com/getzep/graphiti)