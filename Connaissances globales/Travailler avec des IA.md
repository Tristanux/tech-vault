# Travailler avec des IA

Comment je travaille avec des agents IA, repensé depuis les bases avec Socrate le
2026-12-11. Cette note garde **ce qui est décidé et pourquoi**, en court. Le fil complet
de la discussion, dans l'ordre où c'est venu, est archivé :
[[Archives/Travailler avec des IA, journal du 2026-12-11|journal du 2026-12-11]].

- Le schéma en une page : [[Connaissances globales/Organisation des agents|Organisation des agents]].
- Ce que disent les sources : [[Connaissances globales/Pratiques agents, confrontation aux sources|Pratiques agents, confrontation aux sources]].

**État : le mur est construit et la migration terminée (2026-12-11).** Tous les agents
tournent sous le compte `agents` ; l'ancienne installation est supprimée. Le reste du
schéma n'est pas construit ; YouTube est en pause jusqu'à sa reconstruction. Premier
terrain d'essai (2026-12-14) : CharSheets, repris des docs en une première version
minimale, avant YouTube. Disposition :
[[Connaissances globales/Tooling|Tooling]] ; déroulé :
[[Archives/Mise en œuvre, étape 1 le mur|Mise en œuvre, étape 1 : le mur]].

**Pour reprendre la discussion avec un autre agent** : comment me parler est dans
[[Connaissances globales/Working with me|Working with me]]. Les projets (`~/projects`) sont des exemples.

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
- **Socrate** : à côté de moi, hors des projets. Réfléchir, outillage, quotidien.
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
    ne détient rien et ne décide pas à ma place. Si on le retire, rien ne casse. Son rôle
    est les runs en parallèle (tampon et filtre devant plusieurs chantiers), pas le relais
    d'un run seul, qui a calé dans les traces. Option non validée : on tranche sur une
    mesure de son coût, sur quelques runs réels, à la reconstruction de YouTube.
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
- Seuls moi et Socrate écrivons dans les deux premiers ; les équipiers proposent. Dans le
  projet, c'est le développeur qui écrit.
- **En cas de contradiction, l'étage supérieur gagne**, et la contradiction m'est
  signalée. Un skill de projet peut préciser une règle commune, jamais la contredire ;
  s'il en a besoin, c'est que la règle commune est mal placée ou mal écrite.
- **La mémoire et les skills d'un projet font partie de sa machine.** L'opérateur n'en
  écrit pas et remonte ce qu'il apprend ; le développeur les écrit ; tout est sous git et
  relu aux jalons. Raison : une tâche au long cours ne doit pas dériver parce qu'elle s'est
  fabriqué une mémoire qui contredit les consignes de départ. Le risque est réel : une
  leçon notée après un contournement, plus précise et plus récente qu'une règle générale,
  tend à l'emporter, et dans une longue session les consignes du début pèsent de moins en
  moins.
- **Hermes ne gère pas mémoire et skills tout seul** : relecture automatique en
  arrière-plan et entretien automatique des skills coupés sur tous les profils. On les
  fait évoluer nous-mêmes, explicitement, en conversation, selon les besoins. Raison :
  sur 205 écritures de skills dans `poto`, 191 venaient de cette relecture (2026-12-11).
  Reste l'agent qui écrit de lui-même en conversation, poussé par les consignes de
  Hermes : chaque écriture attend mon accord (`write_approval`, un contrôle plutôt
  qu'une consigne).
- Une fiche de poste est un skill chargé à la demande. Elles restent vides tant qu'aucune
  règle n'est mûre.
- **L'étage « Moi » est écrit** (2026-12-11) : [[Connaissances globales/Working with me|Working with me]], six règles
  tirées de cinq jours de traces (analyse et preuves : `~/analysis/output/`), passées une
  à une contre ces notes. C'est la source de vérité ; les notes y renvoient au lieu de la
  répéter, et ce qu'un agent charge (`/home/workshop/AGENTS.md`) en est une copie.
- Dans un projet : un socle commun court lu par tous (ce qu'est le projet, où sont les
  choses, comment remonter un problème), puis chaque manteau charge ce que sa tâche
  réclame. Le développeur lit les procédures de l'opérateur comme des fichiers à
  modifier, pas comme ses consignes.

### Le mur
- **Un seul mur** : moi seul d'un côté, tous les agents de l'autre, Socrate compris (avec
  plus d'accès ouverts que les équipiers). Construit le 2026-12-11 : compte Unix `agents`,
  dossier commun `/home/workshop`.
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
- Socrate hors de mon compte m'aide encore sur le système ou dans ma home : il prépare, je
  lance moi-même ; ou je lui donne le fichier. Pas de dossier ouvert temporairement. Mon
  mot de passe ne passe jamais par la conversation. Le compte des agents n'a pas `sudo`.

### Ce qui circule entre agents
- **La demande** : le but, à quoi on voit que c'est fini, les limites. Je dicte librement,
  l'agent la met en forme et démarre tout de suite en affichant sa lecture en une ligne ;
  il n'attend mon feu vert que pour l'irréversible (un travail long s'annonce, voir la
  règle 4 de la page commune). Elle ne répète pas ce qui
  est constant.
- **Avant d'engager un travail long, on lève ce qui coûterait cher à refaire** : par une
  question si ça se dit, par un échantillon montré tôt si ça se voit (ce qui relève du
  goût). Ce qui est bon marché à refaire, l'agent le suppose et l'annonce. Qu'une chose
  ne me plaise pas à la fin est normal ; une préférence ne monte dans une fiche que si
  elle revient.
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
- **Le coût : on n'instrumente pas le travail, on analyse ses traces après coup, à la
  demande.** Je suis sur abonnements : ce qui m'importe est de maîtriser ce qui se répète
  (combien de vidéos par semaine, où gagner du temps). Hermes enregistre déjà chaque
  session sans coûter un token à l'agent (appels, tokens, durée, coût estimé, sous-agents,
  heure et outil de chaque message). Quand je règle un workflow, je demande l'analyse
  d'un run : durée par phase, mes interventions, consommation par modèle, projection. Si
  une mesure manque, c'est l'outil qui la note, pas l'agent.
- Signaux de dérive : la même erreur qui revient, un état ou des comptes rendus qui gonflent.

### Choisir le modèle (constat sur 5 jours d'historique, 2026-12-07 → 11)
- Le coût d'une session = appels × contexte relu × prix du modèle. Le contexte pèse plus
  que le modèle : mes grosses sessions (Opus ou Fable, 11 à 16 h, ~250 000 tokens relus à
  chaque appel) font à elles seules la moitié du total ; mes vraies discussions courtes
  ne coûtent presque rien.
- **Le modèle fort ne lit pas, il juge.** Sonnet explore, croise, rédige les notes
  d'étape dans un fichier ; Opus ou Fable ne reçoit que ces notes (10 à 20 000 tokens)
  pour la synthèse, la critique et la décision de fond. Une session neuve par phase,
  jamais un fil de 15 heures.
- Opus reste le bon choix pour le rare et le durable (refonte de fond, irréversible) ;
  Sonnet par défaut pour le reste, **à vérifier** : Anthropic compare les modèles au coût
  par tâche réussie, pas par token (un modèle moins cher qui itère plus peut coûter plus).
  Avant de changer de modèle, essayer l'effort (levier recommandé par Anthropic) ; Fable
  seulement si Opus à effort élevé ne suffit pas. Les coûts de l'historique sont des
  estimations Hermes, pas une facture (abonnements).
- **L'effort compense la précipitation, le modèle compense la compréhension.** La
  réflexion est un brouillon avant la réponse : elle réduit les erreurs sur les problèmes
  à plusieurs étapes (débogage, plan, contraintes croisées), n'apporte rien au mécanique,
  ni connaissance ni goût. Elle se paie en tokens de sortie et en attente, à chaque étape
  d'une boucle d'agent. Sur une dictée chargée, le risque d'un effort bas est l'oubli
  d'une demande secondaire ou d'une correction, pas le contresens ; la lecture en une
  ligne de l'agent sert de filet (raisonné, non mesuré).
- Mode fast : Opus seulement, même qualité, réponse écrite plus vite, facturé plusieurs
  fois plus cher, cache séparé par vitesse. Laissé de côté.
- Continuer un même sujet sur un contexte neuf : `/compress` dans la conversation (résumé,
  suite dans une session neuve, une seule ligne dans la liste selon la doc). La barre
  latérale groupe par projet selon le dossier de lancement.
- Sous-agents : utiles pour chercher ou extraire en gros volume, pas pour croiser ni juger
  (un modèle léger invente plus), ni pour des étapes dépendantes (code). Le modèle du
  sous-agent vient de `delegation.model` du profil, pas de l'agent.

## Constats vérifiés (2026-12-11)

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
tokens d'entrée relus depuis le cache. Le plus gros coût fixe est la description des outils. Coût estimé
par Hermes (grille de prix, pas une facture) : la discussion du 2026-12-11, environ 181
minutes et 233 appels, 21 dollars ; chaque sous-agent de recherche, 3 à 4 centimes.

## Taille de session et coût (mesuré 2026-12-14)

Sur 105 sessions Claude de l'ancien Hermes (coûts estimés au prix catalogue, pas une facture) :
- Chaque tour renvoie tout le contexte ; le cache le facture environ 10 %. Le coût d'un appel monte avec le contexte (Sonnet : +0,012 $ par 100k, Opus : +0,021 $).
- Changer de session ou `/compress` se rentabilise en 3-5 tours au-dessus de ~60-100k, quel que soit le modèle (le rapport écriture/lecture du cache est le même). Avant ~50k, ça ne vaut pas le coup.
- Cache mort (pause de plus d'une heure) : `/compress` coûte environ 4× plus (il relit tout plein tarif), la nouvelle session coûte pareil. Cache mort et gros contexte : nouvelle session.
- Le modèle pèse plus que la taille : un appel Opus coûte environ 2,8× un appel Sonnet au même contexte.
- Non mesuré : la qualité en fonction de la taille (le rapport Chroma « Context rot » montre une baisse progressive sur tous les modèles testés). Les paliers de la jauge (60k / 100k / 150k, `hermes-plugins/context-gauge`) sont donc fondés sur le coût seul.

## À vérifier à la mise en œuvre

Encore ouvert :
- Comment l'étage « Moi » atteint les sessions de projet : Hermes ne lit un `AGENTS.md`
  que du dossier de travail jusqu'à la racine de son dépôt git (vérifié dans le code), donc
  `/home/workshop/AGENTS.md` n'atteint pas un projet ; un lien symbolique est refusé.
  **Réglé pour CharSheets (2026-12-14)** : son `AGENTS.md` commence par une copie de
  `Working with me`, puis ne garde que le spécifique au projet ; vérifié sur une session
  fraîche. Le prix : la copie ne suit pas la note du vault, à resynchroniser à la main.
  Reste YouTube, à la reconstruction, dont l'`AGENTS.md` répète aujourd'hui l'étage « Moi »
  (sections *The human* et *Replying*).
- `/compress` ne recharge pas le prompt système (vérifié 2026-12-14) : tout changement
  d'`AGENTS.md`, de `SOUL.md`, de mémoire ou de skills demande un `/new`.
- Comment l'interface choisit toolsets et skills au démarrage d'une session (supposé : les
  réglages `cli`, non vérifié).
- Les traces de Hermes suffisent-elles à retrouver les phases d'un workflow.
- Comment le petit contrôle sur l'opérateur distingue les manteaux, puisque c'est le même
  agent.

## Questions ouvertes

1. Le rôle de Socrate dans ce schéma, une fois sorti de mon compte.
2. Ce que devient le rôle de l'architecte YouTube (partagé entre les étages communs et le
   manteau de développeur).
3. Qui tient le journal des décisions quand plusieurs chantiers tournent.

### Sujets en attente, relevés à la clôture du 2026-12-11

- La dépendance à Hermes : tout le schéma s'appuie sur ses mécanismes ; que reste-t-il si
  l'outil change ?
- Comment je me sers de Socrate au quotidien pour m'organiser (temps, fichiers, administratif).
- Le passage de YouTube au nouveau schéma.
- Discord : un profil `dehors` dédié au bot (modèle léger par défaut, outils limités,
  mémoire vide ou choisie, son propre token), Socrate retirant le sien. Raison : Hermes
  n'a pas de modèle par plateforme, et sous le profil de Socrate le prompt du bot porte
  sa mémoire, lisible par qui prendrait mon compte Discord.
- La sauvegarde : vault, `tooling` et `youtube-channel` sont poussés sur GitHub en privé
  (2026-12-11), une clé de déploiement par dépôt, à chaque jalon. Avec eux, tout se
  reconstruit sauf les secrets. Hors sauvegarde, choisi : historique Hermes, analyse,
  archives, médias.

## En réserve

Idées évoquées, à ne sortir que si le besoin se présente : un coffre chiffré pour le très
privé ; couper la sortie réseau des agents ; une base SQLite si plusieurs agents doivent
écrire en même temps ; un ménage périodique du journal ; un gestionnaire qui arbitre seul.