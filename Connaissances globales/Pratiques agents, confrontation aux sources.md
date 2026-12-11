# Pratiques agents, confrontation aux sources

Recherche du 2026-12-11 : nos décisions de principe
([[Connaissances globales/Travailler avec des IA|Travailler avec des IA]]) confrontées à
des sources de première main. Trois exécutants ont cherché, Socrate a relu.

**Ce qui est vérifié** : les 84 citations rendues figurent mot pour mot dans les pages
gardées en cache ; les citations de la doc Hermes figurent aussi dans la doc du dépôt
officiel installé sur la machine (`~/.hermes/hermes-agent/website/docs/`, version du
2026-12-08). **Ce qui ne l'est pas** : les verdicts restent une lecture, faite par un
modèle rapide puis relue par Socrate ; les sources penchent nettement du côté d'Anthropic ;
plusieurs sont des docs vivantes sans date.

Pages gardées, pour ne pas les récupérer deux fois (cache, donc temporaire) :
`/home/tle/.hermes/profiles/poto/cache/research/agents-pratiques/` (un `index.md` par thème).

## Verdicts

| Décision | Verdict | Appui principal |
|---|---|---|
| La session de chantier fait l'essentiel, des sous-agents seulement quand ça paie | Confirmé | [Anthropic, 2026-01](https://claude.com/resources/articles/building-multi-agent-systems-when-and-how-to-use-them), [Anthropic, 2025-06](https://www.anthropic.com/engineering/multi-agent-research-system) |
| Un niveau qui ne fait que relayer coûte tokens, attente et information | Confirmé, et mesuré | [LangChain, 2025-06](https://www.langchain.com/blog/benchmarking-multi-agent-architectures), [Anthropic, 2026-01](https://claude.com/resources/articles/building-multi-agent-systems-when-and-how-to-use-them) |
| Un compte rendu est une déclaration, on revérifie | Confirmé | [doc Claude Code](https://code.claude.com/docs/en/best-practices) |
| Un seul écrivain par fichier partagé | Confirmé | [Cognition, 2026-04](https://cognition.com/blog/multi-agents-working) |
| On ne sépare des agents que pour le contexte, les droits ou le parallélisme | Nuancé | [Anthropic, 2026-01](https://claude.com/resources/articles/building-multi-agent-systems-when-and-how-to-use-them) |
| Demande en trois éléments, compte rendu en quatre | Demande confirmée ; le compte rendu en quatre champs est de nous | [Anthropic, 2025-06](https://www.anthropic.com/engineering/multi-agent-research-system) |
| Formats banals, pas de format spécial agent | Confirmé avec nuance | [Anthropic, 2025-09](https://www.anthropic.com/engineering/writing-tools-for-agents) |
| Peu de choses chargées en permanence, le reste à la demande | Confirmé | [doc Claude Code, mémoire](https://code.claude.com/docs/en/memory), [Anthropic, 2026-07](https://claude.com/blog/the-new-rules-of-context-engineering-for-claude-5-generation-models) |
| Un contrôle plutôt qu'une règle ; une règle n'entre qu'après un échec ; on retire | Confirmé | [doc Claude Code](https://code.claude.com/docs/en/best-practices), [Anthropic, 2026-07](https://claude.com/blog/the-new-rules-of-context-engineering-for-claude-5-generation-models) |
| L'état vit sur disque, par chantier | Confirmé | [OpenAI, 2026-08](https://developers.openai.com/cookbook/examples/codex/iterating-development-workflows-with-codex) |
| Trois étages de règles qui héritent | Nuancé | [doc Claude Code, mémoire](https://code.claude.com/docs/en/memory) |
| La qualité baisse sur les longues sessions, on range aux jalons | Confirmé, et mesuré | [Chroma, 2025-07](https://research.trychroma.com/context-rot) |
| Une consigne n'est pas une limite | Confirmé | [doc Claude Code, sécurité](https://code.claude.com/docs/en/security), [OWASP, 2025](https://genai.owasp.org/llmrisk/llm062025-excessive-agency) |
| Le cas dangereux : contenu extérieur + données privées + sortie | Confirmé | [Willison, 2025-06](https://simonwillison.net/2025/Jun/16/the-lethal-trifecta/), [Meta](https://ai.meta.com/blog/practical-ai-agent-security/) |
| Agents fermés par défaut, sans les clés de l'irréversible | Confirmé sur le principe ; « compte Unix séparé » n'est prescrit nulle part tel quel | [OWASP, 2025](https://genai.owasp.org/llmrisk/llm062025-excessive-agency) |
| Un sous-agent n'a jamais plus de droits que son lanceur | Nuancé : dans Hermes ça dépend de la configuration | doc Hermes, délégation |

Rien n'est franchement contredit.

## Chiffres trouvés

- Un système multi-agents consomme typiquement 3 à 10 fois plus de tokens qu'un agent
  seul pour une tâche équivalente ([Anthropic, 2026-01](https://claude.com/resources/articles/building-multi-agent-systems-when-and-how-to-use-them)).
- Un agent consomme environ 4 fois plus de tokens qu'une conversation, un système
  multi-agents environ 15 fois plus ([Anthropic, 2025-06](https://www.anthropic.com/engineering/multi-agent-research-system)).
- Sur une tâche de recherche large et parallélisable, le multi-agents a pourtant battu
  l'agent seul de 90,2 % dans l'évaluation interne d'Anthropic ([Anthropic, 2025-06](https://www.anthropic.com/engineering/multi-agent-research-system)) : les
  sous-agents paient quand le travail est vraiment parallèle.
- Cible donnée pour un fichier de règles chargé à chaque session : moins de 200 lignes
  ([doc Claude Code, mémoire](https://code.claude.com/docs/en/memory)).

## Ce que ça change pour nous

1. **Mon retour d'expérience YouTube est confirmé par des mesures publiées** : le relais
   coûte, et les équipes qui ont empilé des agents de planification, d'exécution et de
   relecture ont perdu du contexte à chaque passage ([Anthropic, 2026-01](https://claude.com/resources/articles/building-multi-agent-systems-when-and-how-to-use-them)).
2. **Un critère de découpage qu'on n'avait pas** : découper par contexte, pas par type de
   travail. Celui qui fait une fonctionnalité fait aussi ses tests, parce qu'il a déjà le
   contexte ([Anthropic, 2026-01](https://claude.com/resources/articles/building-multi-agent-systems-when-and-how-to-use-them)). Ça conforte la session de chantier et met en garde contre une
   chaîne de rôles.
3. **Une nuance sur « la session tient beaucoup d'outils »** : un jeu d'outils resserré,
   adapté à la responsabilité, peut améliorer la fiabilité ([Anthropic, 2026-01](https://claude.com/resources/articles/building-multi-agent-systems-when-and-how-to-use-them)). Beaucoup
   d'outils dans une seule session a donc un coût à surveiller.
4. **L'étage « métier » n'existe pas comme règles héritées** dans les outils regardés
   (constat d'absence, pas une affirmation des sources) : le savoir de métier y vit dans
   des skills, dont seuls le nom et la description occupent le contexte tant qu'ils ne
   sont pas déclenchés ([doc Agent Skills](https://docs.claude.com/en/docs/agents-and-tools/agent-skills/overview)). Une fiche de poste serait donc
   un skill, pas un fichier lu à chaque session.
5. **Attention à l'approbation à l'aveugle** : une validation humaine peut être confirmée
   sans être lue ([Meta](https://ai.meta.com/blog/practical-ai-agent-security/)). À garder en tête pour « l'agent prépare,
   j'appuie » appliqué partout.
6. **Couper la sortie réseau** désamorce aussi le cas dangereux, puisqu'il faut les trois
   ingrédients réunis ([Willison, 2025-06](https://simonwillison.net/2025/Jun/16/the-lethal-trifecta/)). C'est une déduction, on ne l'avait pas listée.
7. **Un relecteur vaut par son contexte neuf**, pas par un rôle de relecteur ([Cognition, 2026-04](https://cognition.com/blog/multi-agents-working)).

## Ce que la doc Hermes dit (dépôt officiel local)

- **Les profils ne sont pas une frontière de sécurité** : ils séparent les données de
  Hermes, pas le compte ; et un `SOUL.md` ne fait respecter aucune limite de dossier
  (`user-guide/profiles.md`). Le mur doit donc être tenu par le système.
- **Le backend Docker fait passer le terminal, les fichiers et `execute_code`** dans un
  même conteneur (`user-guide/features/tools.md`). C'est une alternative au compte Unix
  séparé : l'agent reste où il est, ses mains sont dans le conteneur.
- **L'app desktop sait se connecter à un backend ailleurs**, en HTTP(S) ou par SSH
  (`user-guide/multi-connection-desktop.md`). Le cas « même machine, autre compte » n'est
  pas décrit tel quel.
- **Approbations** : trois modes (`smart` par défaut, `manual`, `off`), et la doc précise
  que les règles de refus ne sont pas un bac à sable (`user-guide/security.md`).
- **Réserve levée** : un sous-agent ne connaît rien de la conversation, mais il reçoit
  automatiquement les fichiers de règles du projet (`.hermes.md`, `AGENTS.md`), pas le
  `SOUL.md` (`user-guide/features/delegation.md`). La demande n'a donc pas à les répéter.
- **Un sous-agent peut avoir d'autres droits que son lanceur** si on le route vers un
  autre profil : il prend alors les identifiants et la politique de terminal de ce profil
  (`user-guide/features/delegation.md`).

## Non trouvé

- Aucun texte ne codifie un compte rendu en quatre champs : c'est notre convention.
- Pas de mesure isolée du coût d'un seul étage de relais ; les chiffres portent sur le
  multi-agents en général.
