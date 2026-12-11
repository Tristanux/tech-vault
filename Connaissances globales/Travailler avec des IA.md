# Travailler avec des IA

Comment je travaille avec des agents IA, repensé depuis les bases avec Poto le
2026-12-11. Cette note garde **ce qui est décidé et pourquoi**, en court. Le fil complet
de la discussion, dans l'ordre où c'est venu, est archivé :
[[Archives/Travailler avec des IA, journal du 2026-12-11|journal du 2026-12-11]].

- Le schéma en une page : [[Connaissances globales/Organisation des agents|Organisation des agents]].
- Ce que disent les sources : [[Connaissances globales/Pratiques agents, confrontation aux sources|Pratiques agents, confrontation aux sources]].

**État : principes décidés, rien n'est construit.** L'existant (projet YouTube, profils
Hermes) ne suit pas ce schéma. Prochaine étape : préparer la mise en œuvre pour un autre
agent.

**Pour reprendre la discussion avec un autre agent** : réponses courtes, informelles, en
français ; pas de récapitulatif point par point ; le détail seulement sur demande ; une
question à la fois, sous forme d'options. Les projets (`~/projects`) sont des exemples.

## Priorité absolue : ne pas refaire un empilement

**À relire avant toute mise en œuvre.** Cette note contient beaucoup d'idées qui semblent
bonnes une par une. Le danger est de reproduire ce qu'on veut quitter : un bloc de
consignes par bonne idée, des scripts autour, et de nouveau un système trop gros.

- Cette note est un **réservoir d'idées, pas un cahier des charges**. « Décidé » veut dire
  « d'accord sur le principe », pas « à écrire dans les instructions d'un agent ».
- À la mise en œuvre : partir du plus petit noyau, élaguer et supprimer ce qui ne sert
  pas, organiser pour que ça ne s'accumule pas.
- Trois garde-fous : une idée n'entre dans les instructions que quand son absence a fait
  mal une fois ; ce qui est chargé en permanence a un budget de taille ; ce qu'un contrôle
  peut tenir ne s'écrit pas en consigne.
- Le budget est un ordre de grandeur (« ça tient sur une page »), pas un comptage de
  tokens. Le dépasser nettement est un signal pour faire du ménage, pas un blocage.

## Décisions

### Ma posture
- Le résultat avant le système : les IA sont un moyen.
- Je lâche le *comment* ; je garde le *quoi* et le « est-ce bon ». Je juge le résultat.
- Ma curiosité technique passe par les conversations, pas par l'obligation de tout suivre.
- Mon poste est de diriger des agents, et je veux le faire bien, avec un setup propre.

### Qui fait quoi
- **Moi** : je décide.
- **Poto** : à côté de moi, hors des projets. Réfléchir, outillage, quotidien.
- **Un équipier par projet** (*teammate*) : le seul agent du projet. Il connaît le projet
  et endosse un **manteau** (*hat*) : un skill et des outils choisis au lancement, pas une
  identité. Mêmes droits sur le projet quel que soit le manteau.
  - **Développeur** : construit et modifie la machine du projet. Pendant mes essais, il
    corrige et fait évoluer le code.
  - **Opérateur** : fait tourner la machine. Il ne corrige jamais le code ni le
    fonctionnement du projet en cours de route (il peut tourner en parallèle d'autres) :
    il remonte le problème, un développeur s'en occupe plus tard. Un petit contrôle
    repère ou refuse une modification de la machine faite sous ce manteau.
  - **Coordinateur** : aiguilleur placé devant, pas au-dessus. Il lance la bonne session
    puis s'efface ; il lit les états des chantiers et m'alerte quand l'un est bloqué ; il
    ne détient rien et ne décide pas à ma place. Si on le retire, rien ne casse. Je garde
    ce point d'entrée pour le confort, en surveillant son coût ; s'il est trop cher, je
    parle directement aux sessions de chantier.
- **La session de chantier** est l'unité de travail : un équipier sur un chantier (une
  vidéo, une fonctionnalité). Elle fait l'essentiel elle-même et est autonome en règles :
  je peux lui donner des ordres directement sans rien perdre. Raison : sur YouTube, j'ai
  constaté qu'un agent posé au-dessus qui relaie gâche des tokens pour peu d'apport, ce
  que des mesures publiées confirment.
- **Les exécutants jetables** : on en lance un quand le travail est séparable et que seul
  son résultat compte, jamais « parce que c'est un autre métier ». On découpe par
  contexte, pas par type de travail.
- La spécialisation passe par les skills, et chaque skill a une puissance de modèle par
  défaut, pour ne pas lancer trop gros ; on monte d'un cran après un échec dû au modèle.

### Les règles : trois étages
- **Moi** (qui je suis, comment me parler), **le métier** (une fiche de poste par
  domaine), **le projet**. Chacun hérite du précédent. Une règle va à l'étage le plus haut
  où elle reste vraie pour tout ce qui est en dessous.
- Seuls moi et Poto écrivons dans les deux premiers ; les équipiers proposent. Dans le
  projet, c'est le développeur qui écrit.
- **En cas de contradiction, l'étage supérieur gagne**, et la contradiction m'est
  signalée. Un skill de projet peut préciser une règle commune, jamais la contredire ;
  s'il en a besoin, c'est que la règle commune est mal placée ou mal écrite.
- Une fiche de poste est un skill chargé à la demande. Elles restent vides tant qu'aucune
  règle n'est mûre.
- Dans un projet : un socle commun court lu par tous (ce qu'est le projet, où sont les
  choses, comment remonter un problème), puis chaque manteau charge ce que sa tâche
  réclame. Le développeur lit les procédures de l'opérateur comme des fichiers à
  modifier, pas comme ses consignes.

### Le mur
- **Un seul mur** : moi seul d'un côté, tous les agents de l'autre, Poto compris (avec
  plus d'accès ouverts que les équipiers). Planifié, pas fait.
- Fermé par défaut, on ouvre le nécessaire. Tenu par le système (comptes, droits), pas par
  des consignes : une consigne n'est pas une limite.
- Le cas dangereux est l'agent qui cumule contenu extérieur non fiable, données privées et
  moyen d'envoyer dehors.
- **Trois classes d'accord** : réversible et dans le mur, l'agent agit seul ; traverse le
  mur mais se défait ou pèse peu, accord groupé ou outil étroit autorisé d'avance ;
  irréversible ou lourd (publier, payer, envoyer, supprimer, base de données ou
  configuration avec impact), mon accord explicite, un par un. Une demande d'accord qui
  revient souvent est un défaut à corriger.
- « Réversible » veut dire qu'on sait revenir à l'état d'avant par une commande connue.
  Git couvre le code et le texte, pas une base ni une configuration hors dépôt.
- Poto hors de mon compte m'aide encore sur le système ou dans ma home : il prépare, je
  lance moi-même ; ou j'ouvre un dossier précis le temps d'une tâche. Mon mot de passe ne
  passe jamais par la conversation. Le compte des agents n'a pas `sudo`.

### Ce qui circule entre agents
- **La demande** : le but, à quoi on voit que c'est fini, les limites. Je dicte librement,
  l'agent la met en forme et démarre tout de suite en affichant sa lecture en une ligne ;
  il n'attend mon feu vert que pour le long ou l'irréversible. Elle ne répète pas ce qui
  est constant.
- **Le compte rendu** : le résultat, ce qui est vérifié ou supposé, ce qui n'a pas marché,
  ce qui m'attend. Celui d'un exécutant est une déclaration : qui l'a lancé revérifie ce
  qui porte le résultat. Si c'est trop lent, on changera.
- **L'état** : un fichier par chantier, écrit par sa session, réécrit en place, sur un
  écran (en cours, ensuite, bloqué ou en attente de moi). Il sert à la fois de mémoire à
  l'agent et de tableau de bord pour moi ; le « comment ça marche » s'explique à la demande.
- **La décision** : un journal où l'on ne fait qu'ajouter, cinq lignes par entrée, avec mes
  décisions et celles prises sans moi, signalées. Consulté, pas chargé. Une décision qui en
  remplace une autre le dit. Pas de nettoyage automatique ; si des dérives apparaissent,
  penser aux vieilles décisions mal tenues et faire un ménage ponctuel.
- **Un seul écrivain par fichier partagé.** À rouvrir si le parallélisme le réclame.
- **Le rangement** à chaque jalon et quand je dis qu'on clôture : état à jour, décisions
  remplacées marquées, restes retirés, commit, ce qui n'est pas clos est dit.
- **Parallélisme** : prévenir par la structure (chaque chantier a son espace) ; laisser la
  ressource partagée arbitrer (file d'attente ou verrou dans l'outil) ; pour l'imprévu, le
  chantier s'arrête proprement, l'écrit dans son état, le coordinateur m'alerte et je décide.

### Bonnes pratiques pour un projet mené par des agents
- Pas de format spécial agent : le banal (texte, Markdown, JSON, outils et arborescences
  standards) est ce qu'un agent comprend le mieux.
- Trouvable sans lire : noms explicites, chaque chose à un seul endroit, petits fichiers.
- Peu de choses chargées en permanence, le reste à la demande.
- Un contrôle exécutable plutôt qu'une consigne écrite.
- On lâche la documentation de confort pour humains, pas la clarté du code.
- Schémas en Mermaid dans les notes.

### Vérifier et corriger
- Trois niveaux : la machine vérifie le mécanique, l'agent revérifie ses exécutants, et moi
  seulement ce qui demande mon jugement.
- Mon curseur suit le risque : toujours l'irréversible ou le coûteux, le reste par
  sondage, plus serré au début d'un projet.
- On corrige d'abord le résultat. Si l'erreur revient, la cause : une demande plus claire,
  puis un contrôle, et en dernier une règle au bon étage.
- Signaux de dérive : la même erreur qui revient, un état ou des comptes rendus qui gonflent.

## Constats vérifiés (2026-12-11)

Sur ma machine :
- Tous les agents tournent sous mon compte `tle`, sans cloison. Aucun profil ne déclare de
  bac à sable. Poto peut lire `~/.ssh`, `~/.gnupg`, `~/.mozilla`, `~/.hermes/.env` et le
  vault Perso. Pas de `sudo` sans mot de passe.
- `/home/tle` est en `700` (btrfs), donc fermé aux autres comptes. `/mnt/storage`, où vit
  le vault Perso, est un disque `fuseblk` monté en `777` pour tous : un autre compte le
  lirait quand même.
- 8 profils Hermes, dont trois rôles YouTube doublés d'un « lab ».

Dans la doc Hermes du dépôt officiel local (version du 2026-12-08) :
- Les profils ne sont pas une frontière de sécurité.
- Le backend Docker fait passer terminal, fichiers et code dans un conteneur : une
  alternative au compte Unix séparé.
- L'app desktop sait se connecter à un backend ailleurs (HTTP(S) ou SSH).
- Un sous-agent reçoit automatiquement les fichiers de règles du projet (`AGENTS.md`), pas
  le `SOUL.md` ni la mémoire. Il hérite des outils de qui le lance ; routé vers un autre
  profil, il en prend les droits.
- Une session se lance avec des toolsets et des skills préchargés ; un skill ne donne ni ne
  retire d'outils.

Mesuré sur trois sous-agents du profil `poto` : environ 13 600 caractères de consignes,
dont un index de 3 300 caractères pour 41 skills (jamais leur contenu) ; 95 à 97 % des
tokens d'entrée relus depuis le cache. Le plus gros coût fixe est la description des outils.

## À vérifier à la mise en œuvre

- Compte Unix séparé pour tenir le mur (décidé : « bien derrière son user ») ; le backend
  Docker reste une alternative connue.
- Le trou `/mnt/storage`.
- La liste de ce qu'on ouvre à Poto et à chaque projet.
- La dictée et le micro, qui tournent dans ma session.
- L'app desktop reliée à un backend sous un autre compte de la même machine : pas décrit
  tel quel dans la doc.
- Comment l'app desktop choisit toolsets et skills au démarrage d'une session.
- Comment le petit contrôle sur l'opérateur distingue les manteaux, puisque c'est le même
  agent.

## Questions ouvertes

1. **Mise en œuvre : on commence par le mur** (décidé). Raison : il faudra sans doute
   réinstaller et reconfigurer Hermes de zéro, proprement, derrière son propre compte ;
   c'est l'outillage de base, et tout le reste se monte dedans. J'en profiterai pour
   régler Hermes au plus juste. Le brouillon de la demande pour l'agent qui met en place :
   [[Connaissances globales/Mise en œuvre, étape 1 le mur|Mise en œuvre, étape 1 : le mur]].
   Confirmé : installation minimale (Poto seul), sauvegarde en préalable. Il reste trois
   points à confirmer par moi, listés à la fin de ce brouillon.
2. Le rôle de Poto dans ce schéma, une fois sorti de mon compte.
3. Ce que devient le rôle de l'architecte YouTube (partagé entre les étages communs et le
   manteau de développeur).
4. Qui tient le journal des décisions quand plusieurs chantiers tournent.

### Sujets laissés de côté, relevés à la clôture du 2026-12-11

À traiter :
- **Les agents qui s'écrivent eux-mêmes : décidé, on applique la règle de la machine.**
  La mémoire et les skills d'un projet font partie de sa machine : l'opérateur n'en écrit
  pas et remonte ce qu'il apprend ; le développeur les écrit ; dans les étages communs,
  seuls moi et Poto. Tout sous git, relu aux jalons. Ma raison : une tâche au long cours ne
  doit pas dériver parce qu'elle s'est fabriqué une mémoire qui contredit les consignes
  de départ. Ce n'est pas une question d'économie, les tailles sont raisonnables.
  - Ma question : ce risque existe-t-il vraiment ? Réponse de Poto : oui, par deux voies.
    **D'une session à l'autre** : l'agent bute, contourne, et note son contournement
    comme une leçon ; la leçon, plus précise et plus récente qu'une règle générale, tend
    à l'emporter, d'autant que Hermes demande à ses agents de suivre les skills qui
    correspondent à la tâche. Hermes met lui-même ses agents en garde : une note de
    mémoire écrite comme un ordre peut prendre le pas sur une demande ultérieure.
    **Dans une même longue session** : pas besoin de skill, les consignes du début pèsent
    moins à mesure que le contexte se remplit.
  - Ce qui protège : l'opérateur n'écrit pas ; les règles de base sont dans le fichier
    de règles du projet, relu à chaque session ; rangement aux jalons ; repartir des
    fichiers plutôt que prolonger une session.
  - À vérifier à la mise en œuvre : peut-on couper l'écriture de mémoire et de skills
    pour une session donnée.
- **Les sauvegardes.** « La réversibilité remplace une partie de la vérification » ne tient
  que si elles existent. Constaté : le vault tech, `tooling` et `youtube-channel` sont des
  dépôts git sans dépôt distant ; aucun outil ni minuterie de sauvegarde trouvé sur la
  machine ; `syncthing` est installé, ce qu'il synchronise n'a pas été regardé.
- **Vouloir clairement : décidé sur le principe.** Chez moi les deux vivent en parallèle :
  en général je sais ce que je veux mais je ne précise pas tout ou je ne pense pas à
  tout, donc on précise par des questions ; et même le travail fini, il y a des choses
  dont je ne peux pas savoir d'avance si elles me plairont.
  - Lecture de Poto : ce ne sont pas deux systèmes, ce sont deux moments de la même
    boucle, et une seule règle les couvre : **avant d'engager un travail long, lever ce
    qui coûterait cher à refaire, par une question si ça se dit, par un échantillon si
    ça se voit.** Ce qui est bon marché à refaire, l'agent le suppose et l'annonce.
  - Ça précise « l'agent démarre tout de suite » : il démarre sur ce qui est clair, pose
    seulement les questions qui bloquent, et montre tôt un échantillon de ce qui relève
    du goût. Qu'une chose ne me plaise pas à la fin est normal ; une préférence ne monte
    dans une fiche que si elle revient.
  - Validé par moi.
- **Voir le coût** (en cours). On a dit plusieurs fois « on surveillera le coût » sans dire
  avec quoi.
  - Mon cadrage : je suis sur abonnements, donc je surveille ma consommation, pas des
    euros. Ce qui compte, c'est de maîtriser ce qui se répète : quand je monte un
    workflow (créer une vidéo), savoir si je peux en faire une par semaine ou deux par
    jour, et où gagner du temps. Je ne veux pas mesurer en permanence ni faire remonter
    le coût à chaque job ; plutôt un mode de suivi que j'active quand je teste, léger le
    reste du temps.
  - Constat de Poto : il faut séparer enregistrer et rapporter. **L'enregistrement est
    déjà fait par Hermes, pour chaque session, sans coûter un token à l'agent** (c'est le
    logiciel qui compte, pas le modèle) : appels, tokens, durée, coût estimé, lien entre
    une session et ses sous-agents, et l'heure et l'outil de chaque message. Exemple du
    2026-12-11 : cette discussion, environ 181 minutes, 233 appels, coût estimé 21
    dollars ; les trois sous-agents de recherche, 3 à 4 centimes chacun (estimation
    d'après une grille de prix, pas une facture).
  - Ce qui coûterait, c'est de demander à l'agent de suivre et de rapporter lui-même le
    détail pendant le travail. Poto retire donc sa proposition d'une ligne de coût dans
    chaque compte rendu.
  - Proposition révisée : **on n'instrumente pas le travail, on analyse ses traces après
    coup, à la demande.** Quand je règle un workflow, je demande l'analyse d'un run :
    durée totale, répartition par phase, mes interventions, consommation par modèle, et
    la projection (combien par semaine). À vérifier sur un premier cas réel : que les
    traces suffisent à retrouver les phases. Si un outil doit mesurer quelque chose,
    c'est l'outil qui le note, pas l'agent.

Peut attendre :
- La dépendance à Hermes : tout le schéma s'appuie sur ses mécanismes ; que reste-t-il si
  l'outil change ?
- Comment je me sers de Poto au quotidien pour m'organiser (temps, fichiers, administratif).
- Le passage de YouTube au nouveau schéma.

## En réserve

Idées évoquées, à ne sortir que si le besoin se présente : un coffre chiffré pour le très
privé ; couper la sortie réseau des agents ; une base SQLite si plusieurs agents doivent
écrire en même temps ; un ménage périodique du journal ; un gestionnaire qui arbitre seul.
