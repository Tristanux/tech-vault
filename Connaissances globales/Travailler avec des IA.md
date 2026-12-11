# Travailler avec des IA

Fil d'une réflexion de fond avec Poto : comment je travaille avec des agents IA, depuis
les bases. Notes en vrac, dans l'ordre où c'est venu. On réfléchit, on ne construit rien.

**Pour reprendre avec un autre agent** : lis cette note, puis continue la discussion à
partir de « Questions ouvertes ». Réponses courtes, informelles, en français ; pas de
récapitulatif point par point ; le détail seulement sur demande ; une question à la fois,
sous forme d'options. Les projets (`~/projects`) ne servent que d'exemples, on ne les
corrige pas.

## 2026-12-11

### Point de départ
- Quelques semaines de travail intensif avec Hermes Agent : projet YouTube multi-agents,
  agent généraliste (Poto), outillage. Beaucoup appris en tâtonnant.
- Constat de Poto en regardant vite : 8 profils d'agents (3 rôles doublés d'un « lab »),
  et un `AGENTS.md` YouTube plein de règles très précises qui ressemblent à des cicatrices
  d'incidents.

### Ce qui est posé
- **Résultat avant système.** Les IA sont un moyen. Je lâche le *comment* (code, étapes,
  détails d'exécution) : les agents sont trop forts et trop rapides pour que je suive.
- **Je garde le *quoi* et le « est-ce bon ».** Je veux voir les résultats et pouvoir
  vérifier. Lâcher le comment sans tenir ça, c'est espérer, pas déléguer.
- **La curiosité reste.** J'aime comprendre comment ça marche ; ça passera par les
  conversations, pas par une obligation de tout suivre.
- **Mon nouveau poste : diriger des agents.** C'est à ça que je sers maintenant, et je
  veux le faire bien, avec un setup propre.

### Idées de Poto (à éprouver, pas des mesures)
- Un agent lit presque comme un humain, mais arrive sans mémoire, lit vite, croit ce qui
  est écrit et ne se plaint jamais. Donc « lisible pour un agent » = lisible pour un
  nouveau venu amnésique.
- Ce qu'on peut lâcher : le confort humain (mise en forme, prose d'explication, règles
  dues à l'outil humain, ex. la règle du `|` dans les tableaux à cause d'Obsidian).
- Ce qui compte plus : noms explicites, une seule source de vérité, outils qui se
  décrivent eux-mêmes (`film <verb> --help`), vérifications exécutables plutôt que
  consignes, zéro doc périmée.
- Piège : l'humain freine la complexité parce qu'il en souffre ; l'agent non, il devient
  juste plus lent, plus cher et se trompe plus. Il faut un autre signal que ma gêne.
- L'image de « l'équipe » trompe : un agent n'apprend pas d'une session à l'autre (tout
  doit être déposé dans son environnement) ; ce sont le même cerveau à plusieurs bureaux
  (on ne sépare que pour le contexte, les droits ou le parallélisme) ; personne ne me
  contredit ni ne porte la responsabilité.
- Le poste ressemble plus à concepteur de poste de travail qu'à chef d'équipe. Trois
  compétences : **vouloir clairement**, **équiper**, **juger**.
- La seule chose que j'écris moi-même : l'intention (ce que je veux, ce qui est réussi).

### Mon idée à creuser
- Puisque les agents font le travail, le projet n'a plus à être lisible par un humain :
  on l'optimise pour que les agents comprennent vite et bien. L'humain a une petite doc à
  côté, entretenue par un agent, pour le général et le suivi.

### Ce qui me coûte le plus : équiper
- L'empilement de règles, où on ne comprend plus ce qui se passe.
- Ma vraie inquiétude : la dérive. Comme je ne relis pas, les agents s'organisent presque
  comme ils veulent ; est-ce qu'ils empilent des bêtises et se vissent peu à peu
  eux-mêmes ? (Poto : oui, c'est le mécanisme attendu, une règle s'ajoute après chaque
  incident et rien ne pousse à en retirer.)
- **Direction retenue : repartir plus simple.** D'abord une hiérarchie de base des
  agents ; ensuite seulement, les rendre plus efficaces.

### Hiérarchie de base (en cours)
- **Moi** : je décide.
- **Poto**, à côté de moi, en co-créateur : réfléchir, gérer mon tooling et mon travail
  au quotidien, de mon point de vue à moi. Pas dans un projet.
- **Un gestionnaire par projet** : mon seul interlocuteur pour ce projet. Il a des
  assistants en dessous, que je ne vois pas.
- **Fiches de poste par domaine** (technique, documentaire…) : décidé sur le principe.
  Très haut niveau : ma manière de travailler et mes préférences, pas des recettes. Ce
  sont des règles partagées qu'un exécutant charge, pas des agents permanents.
  **Seuls moi et Poto y écrivons** ; les gestionnaires proposent.
- **Le spécifique du projet** (code, outils, particularités) appartient au gestionnaire du
  projet et à ses agents, qui héritent de la fiche du domaine pour les règles de base.
- Ça fait trois étages de règles (formulation de Poto) : **moi** (qui je suis, comment me
  parler ; vrai pour tout agent), **le métier** (fiche de poste), **le projet**.
  Exemple d'aujourd'hui : l'étage « moi » existe déjà, mais recopié à la main dans
  l'`AGENTS.md` YouTube et dans le profil de Poto.

## Questions ouvertes
1. **En cours : la hiérarchie de base.** Les fiches de métier : n'écrire que l'étage
   « moi » et laisser une fiche naître quand un deuxième projet a besoin de la même règle
   (recommandé par Poto), ou écrire dev et doc dès maintenant ?
2. Parqué : comment empêcher la dérive des règles (qui a le droit d'en ajouter, qui en
   retire).
3. Le « comment ça marche » pour moi : expliqué à la demande (recommandé par Poto), doc
   entretenue, ou une page courte entretenue + le reste à la demande ?
4. Plus tard : comment vérifier sans y passer mes journées.
