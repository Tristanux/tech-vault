# Travailler avec des IA

Fil d'une réflexion de fond avec Poto : comment je travaille avec des agents IA, depuis
les bases. Notes en vrac, dans l'ordre où c'est venu. On réfléchit, on ne construit rien.

**Pour reprendre avec un autre agent** : lis cette note, puis continue la discussion à
partir de « Questions ouvertes ». Réponses courtes, informelles, en français ; pas de
récapitulatif point par point ; le détail seulement sur demande ; une question à la fois,
sous forme d'options. Les projets (`~/projects`) ne servent que d'exemples, on ne les
corrige pas.

## Priorité absolue : ne pas refaire un empilement

**Très important, à relire avant toute mise en œuvre.** Cette note accumule beaucoup
d'idées qui semblent bonnes une par une, et on va continuer à en ajouter. Le danger est de
reproduire exactement ce qu'on veut quitter : des instructions énormes, un bloc de
consignes par bonne idée, des scripts autour, et de nouveau un système trop gros.

- Cette note est un **réservoir d'idées, pas un cahier des charges**. « Décidé » ici veut
  dire « d'accord sur le principe », pas « à écrire dans les instructions d'un agent ».
- Le jour où on met en œuvre : partir du plus petit noyau possible, **élaguer et supprimer
  ce qui ne sert pas**, et organiser pour que ça ne s'accumule pas.
- Garde-fous (proposés par Poto, validés tous les trois) : une idée n'entre dans les
  instructions que quand son absence a fait mal une fois ; ce qui est chargé en
  permanence a un budget de taille ; ce qu'un contrôle peut tenir ne s'écrit pas en
  consigne.
- **Le budget est un ordre de grandeur, pas un comptage** : « ça tient sur une page »,
  « sur un écran ». On ne compte pas les tokens. Le dépasser nettement est un signal pour
  faire du ménage, pas une limite qui bloque.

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

### Hiérarchie de base (structure retenue, rien de construit)
Qui parle à qui :
- **Moi** : je décide.
- **Poto**, à côté de moi, en co-créateur : réfléchir, gérer mon tooling et mon travail
  au quotidien, de mon point de vue à moi. Pas dans un projet.
- **Un gestionnaire par projet** : mon seul interlocuteur pour ce projet. Il a des
  assistants en dessous, que je ne vois pas.

Où vivent les règles, trois étages, chacun hérite du précédent :
1. **Moi** : qui je suis, comment me parler. Vrai pour tout agent. Écrit par moi et Poto.
2. **Le métier** : une fiche de poste par domaine (technique, documentaire…). Très haut
   niveau : ma manière de travailler et mes préférences, pas des recettes. Des règles
   qu'un exécutant charge, pas des agents permanents. Écrit par moi et Poto ; les
   gestionnaires proposent.
3. **Le projet** : code, outils, particularités. Appartient au gestionnaire du projet.

État : la structure est posée pour savoir où ranger une règle le jour où elle arrive.
**Les fiches de métier restent vides pour l'instant** (pas d'idée de règle assez mûre) ;
elles se rempliront au fur et à mesure, au bon étage. Aucun agent n'est écrit ni modifié.

Exemple d'aujourd'hui : l'étage « moi » existe déjà, mais recopié à la main dans
l'`AGENTS.md` YouTube et dans le profil de Poto.

### Sécurité et accès (en cours)
- Mon inquiétude : tout est dans ma home, les agents accèdent à peu près à tout, je ne
  connais pas leurs limites. Je veux que « qui accède à quoi » soit clair et posé dès la
  hiérarchie de base.
- **Constaté par Poto (2026-12-11)** : tout tourne sous mon compte `tle`, sans cloison.
  Depuis sa session, Poto peut lire `~/.ssh`, `~/.gnupg`, `~/.mozilla`, le vault Perso et
  `~/.hermes/.env`. Aucun profil ne déclare de bac à sable dans sa config (donc supposé :
  les agents YouTube sont dans le même cas, non testé depuis leurs sessions). Seule
  limite réelle vue : pas de `sudo` sans mot de passe.
- Principe proposé par Poto : **une consigne n'est pas une limite**, seul le système
  limite. Le risque n'est pas l'agent malveillant mais l'erreur, et l'agent qui lit un
  contenu extérieur piégé ; dangereux quand il cumule contenu extérieur + données privées
  + moyen d'envoyer dehors.
- Zones proposées, qui suivent la hiérarchie : **privé** (clés, navigateur, Perso, mails :
  aucun agent de projet) ; **machine/tooling** (Poto seul) ; **projet** (son gestionnaire
  et ses exécutants, leur dossier et rien d'autre) ; **actes irréversibles vers
  l'extérieur** (publier, payer, envoyer, supprimer : mon accord). Un exécutant n'a
  jamais plus que celui qui l'a lancé.
- Point faible assumé : Poto est de mon côté du mur, avec un accès large.
- **Décidé : un seul mur**, moi + Poto d'un côté, tous les agents de projet de l'autre.
- Isoler mon personnel sans rien externaliser, explication de Poto (rien n'est fait) :
  - Mécanisme : ce que mon compte peut lire, tout agent lancé sous mon compte peut le
    lire. Donc on inverse le défaut : **les agents ne tournent plus sous mon compte**,
    mais sous un compte à eux, à qui on ouvre ce dont ils ont besoin. Mon personnel ne
    bouge pas ; ce sont les agents qui sortent. « Privé » = tout ce qui n'est pas ouvert.
  - Constaté : `/home/tle` est en `700` (btrfs), donc déjà fermé à tout autre compte.
    `/mnt/storage` (où vit le vault Perso) est un disque `fuseblk` monté en `777` pour
    tous : les droits Unix n'y protègent rien, un autre compte le lirait quand même.
  - Deuxième niveau, pour le très sensible : un coffre chiffré fermé par défaut, ouvert
    par phrase de passe quand j'en ai besoin. Limite : ouvert, il est lisible par tout
    ce qui tourne sous mon compte.
  - Limites à garder en tête : ce que je colle dans une conversation est lu ; un
    navigateur piloté par un agent avec mes sessions ouvertes vaut un accès à mes comptes.
  - « Si Poto sort de mon compte, peut-il encore gérer Hermes ? » Oui, parce que Hermes
    sortirait avec les agents : son installation, ses profils et son outillage vivraient
    dans le compte des agents, là où est Poto. Sous mon compte ne resterait que l'app
    desktop, qui se connecte à un backend distant (« Remote gateway », d'après la doc
    Hermes ; non essayé sur cette machine). Ce que Poto perd : ma home, ce qui est le but.
    À vérifier le jour venu : la chaîne voix (micro, dictée), qui tourne dans ma session.
- **Décidé : Poto sort aussi de mon compte**, avec des accès explicites. Le mur devient
  donc : moi seul d'un côté, tous les agents (Poto compris) de l'autre ; Poto a
  simplement plus d'accès ouverts que les agents de projet. **Planifié, pas fait** : rien
  n'est modifié sur la machine.
- Restera à traiter quand on passera à l'acte : le trou `/mnt/storage` (vault Perso
  lisible par tous les comptes), la liste de ce qu'on ouvre à Poto et aux projets, la
  chaîne voix, et comment Hermes le permet concrètement.
- **Décidé sur le principe : les actes irréversibles vers l'extérieur passent par mon
  accord** (publier, payer, envoyer, supprimer).
- « Poto hors de mon compte peut-il encore m'aider sur le système ou ponctuellement dans
  ma home ? » Oui (réponse de Poto, principe, non essayé) : c'est moi qui ouvre la porte,
  au cas par cas. Deux portes : **Poto prépare, j'exécute** (une commande ou un script
  que je lance moi-même dans mon terminal, avec mon mot de passe) ; ou **j'ouvre un
  dossier précis** le temps d'une tâche. Le mot de passe ne passe jamais par la
  conversation. À savoir : `sudo` traverse tout le mur (root lit ma home), donc le
  compte des agents n'a pas `sudo`.
- **Décidé : « l'agent prépare, j'appuie » est la règle générale** pour tout ce qui
  traverse le mur (système, ma home, publier, payer, envoyer), garantie par le fait que
  l'agent n'a pas la clé. Principe : le plus sûr possible par conception ; on desserre si
  c'est trop pénible. Mieux vaut retirer une restriction que d'en avoir oublié une.
  Pour « supprimer », en local : sauvegardes et git plutôt qu'un accord (piste de Poto).

**Sécurité, résumé de ce qui est décidé (rien n'est construit)** : un seul mur, moi d'un
côté, tous les agents de l'autre, Poto compris ; fermé par défaut, on ouvre ce qui est
nécessaire ; les limites sont tenues par le système, pas par des consignes ; ce qui
traverse le mur passe par moi.

### Bonnes pratiques pour des projets pilotés par des agents (en cours)
But : les discuter une par une, puis les sacraliser. Question de départ : sans contrainte
de lisibilité humaine, y a-t-il des structures et formats plus avantageux pour les agents ?

Réponse de Poto (raisonnement et pratique courante, rien de mesuré sur mes projets) :
- Pas de format exotique. Les meilleurs formats pour un agent sont les plus banals
  (texte, Markdown, JSON, arborescences et outils standards) parce que c'est ce qu'il a
  le plus vu. Un format « spécial agent » inventé serait moins bien compris.
- Ce qui change, c'est l'économie : la ressource rare est le contexte de l'agent (ce
  qu'il lit à chaque session) et il est amnésique. Les bonnes structures sont celles qui
  lui font trouver la bonne chose en lisant le moins possible, et se vérifier seul.
- Quatre candidates à discuter :
  1. **Le banal plutôt que l'original** : ce que l'agent connaît déjà ne se documente pas.
  2. **Trouvable sans lire** : noms explicites, une chose à un seul endroit, petits
     fichiers, une carte courte qui pointe au lieu d'expliquer.
  3. **Peu chargé en permanence, le reste à la demande** : chaque ligne toujours lue est
     payée à chaque session et dilue les autres.
  4. **La vérité exécutable plutôt que décrite** : tests, contrôles, commandes qui
     échouent avec un message utile. Une règle tenue par un contrôle n'a plus besoin
     d'être écrite dans une consigne.
- Nuance : ce qu'on lâche, c'est la documentation pour humains, pas la clarté du code ;
  un code simple aux noms clairs est aussi ce que l'agent comprend le mieux.
- **Communication entre agents** (mon constat : c'est bricolé, messages de décision,
  notes, rapports). Avis de Poto : oui, à cadrer au global, mais peu.
  - Mécanisme : les agents sont amnésiques et isolés, donc tout ce qui passe d'un agent
    ou d'une session à l'autre doit être écrit ; si rien n'est fixé, chacun invente son
    canal et ils se multiplient.
  - Cadrer les **sortes** de messages, pas le détail. Quatre suffisent : **la demande**
    (ce que je veux, à quoi on voit que c'est fini), **le compte rendu** (fait, vérifié
    ou supposé, où regarder), **l'état** (où en est le travail, un fichier réécrit en
    place), **la décision** (le pourquoi, journal court où on ne fait qu'ajouter).
    Chaque sorte a un seul endroit par projet ; tout le reste est jetable.
  - Les sortes sont globales (étage « moi »/métier) ; les endroits sont par projet.
  - La hiérarchie à un seul gestionnaire supprime déjà une bonne part du besoin : moins
    d'agents permanents, moins de canaux entre eux.
- **Parallélisme** (ma question : des sous-agents lancés en nombre ne vont-ils pas se
  marcher dessus dans des fichiers partagés ? faut-il un stockage fait pour ça ?). Avis
  de Poto : le risque est réel, un stockage dédié est disproportionné à mon échelle.
  - **Décidé : un seul écrivain par fichier partagé.** Si ça pose des soucis de
    parallélisme plus tard, on verra à ce moment-là : changer la règle, ou trouver un
    moyen pour que les agents communiquent directement entre eux si le gain de
    performance est réel.
  - Solution par la structure : les exécutants
    n'écrivent pas dans le commun, ils rendent leur compte rendu à celui qui les a
    lancés ; seul le gestionnaire écrit l'état et les décisions. Si un exécutant doit
    laisser une trace, c'est dans un fichier à lui, jamais à la suite d'un fichier commun.
  - Déjà en partie pratiqué sur YouTube : « les workers ne committent pas, c'est l'agent
    qui les a lancés » et un worktree séparé pour l'architecte.
  - Si un jour plusieurs agents permanents doivent écrire et interroger en même temps :
    SQLite, banal et bien connu des agents. Pas avant d'en avoir le besoin.
- **Les cadres, un par un** (demande, compte rendu, état, décision ; puis un seul
  écrivain par fichier).
  - **1. La demande** (décidé). Trois éléments : **le but** (quoi et pourquoi, une
    phrase), **fini quand** (ce qu'on peut constater), **les limites** (ce qu'on ne
    touche pas). Le cadre contraint l'agent, pas moi : je dicte librement, c'est le
    gestionnaire qui met ma demande sous cette forme, et il l'utilise telle quelle pour
    ses exécutants. **Il démarre tout de suite en affichant sa lecture en une ligne** ;
    il n'attend mon feu vert que pour un travail long ou irréversible.
    Pas de répétition : la demande ne contient que ce qui change à chaque tâche (trois
    lignes). Ce qui est constant (comment rendre compte, mes préférences, règles du
    projet) vit dans les étages et se charge, ou se désigne par un renvoi d'une ligne,
    jamais par une copie. À vérifier le jour venu : ce qu'un exécutant Hermes charge
    automatiquement.
  - **2. Le compte rendu** (décidé). Quatre éléments, dans cet ordre : **le résultat**
    (fait, pas fait ou en partie, une phrase), **vérifié ou supposé**, **ce qui n'a pas
    marché**, **ce qui m'attend** (une décision, un fichier à ouvrir avec son chemin).
    Même forme d'un exécutant vers le gestionnaire. Le détail sur demande. Le compte
    rendu d'un exécutant est une déclaration, pas un fait : **le gestionnaire revérifie
    ce qui porte le résultat** et signale le reste comme non vérifié. Si c'est trop lent,
    on changera.
  - **3. L'état** (décidé). Un fichier par projet, tenu par le gestionnaire seul, réécrit
    en place, qui tient sur un écran : **en cours**, **ensuite**, **bloqué ou en attente
    de moi**. Pas d'historique (c'est le rôle de git et du journal des décisions). Le
    gestionnaire le lit en début de session, puisqu'il repart de zéro. **Un seul fichier
    pour les deux usages** : mémoire du gestionnaire et tableau de bord pour moi ; le
    « comment ça marche » s'explique à la demande. Si une doc dédiée devient nécessaire,
    on l'extraira à ce moment-là.
  - **4. La décision** (décidé). Un journal par projet où l'on ne fait qu'ajouter, cinq
    lignes au plus par entrée (titre, problème, retenu, pourquoi), écrit par le
    gestionnaire seul. **Journal complet** : mes décisions et celles que le gestionnaire
    a prises seul, signalées comme telles. Critère d'entrée : un choix qu'un agent
    arrivant sans mémoire serait tenté de rouvrir ou de défaire. Consulté, pas chargé ;
    une décision qui en remplace une autre le dit, l'ancienne est marquée remplacée. Pas
    de tâche de fond.
    **À garder en tête** : si un jour on constate des dérives ou des problèmes, penser
    aux anciennes décisions mal tenues comme cause possible, lever l'alerte, et faire un
    nettoyage occasionnel du journal.
    Raisonnement de Poto derrière ces choix :
    - Un journal ne coûte que s'il est lu en entier. Il doit être **consulté, pas
      chargé** : l'agent y cherche avant de changer quelque chose. Grossir ne coûte alors
      presque rien.
    - Le vrai danger est l'entrée périmée qu'un agent trouve et suit. Parade au moment de
      l'écriture, par le seul écrivain : une décision qui en remplace une autre le dit,
      et l'ancienne est marquée remplacée.
    - Le journal garde le pourquoi, pas les règles en vigueur : une décision à respecter
      tous les jours devient un contrôle ou une règle au bon étage.
    - Pas de nettoyage autonome en tâche de fond : un agent qui élague seul les décisions
      est lui-même une source de dérive. Au plus, un ménage que le gestionnaire propose
      et que je valide.
    - Mécanisme général contre l'accumulation, pour ce qui est chargé en permanence
      (règles, état) : **un budget de taille**, pour ajouter il faut retirer ou fusionner.
      C'est la contre-pression qui manque aujourd'hui.
  - **5. Le rangement** (mon idée, décidé). Le gestionnaire fait un petit ménage de tout
    ce qui est en cours, pas seulement des décisions, pour limiter la dérive après une
    longue session. **Déclenché à chaque jalon, et quand je dis qu'on clôture.** Contenu
    court et mécanique : état à jour, décisions remplacées marquées, restes temporaires
    retirés, commit, et ce qui n'a pas pu être clos est dit. Raison du déclenchement par
    jalon : une session ne se termine pas toujours proprement (app fermée, contexte
    épuisé).

### Vérifier et corriger sans y passer mes journées (principes arrêtés)
Explication de Poto (raisonnement, rien de mesuré). Rien de nouveau à construire : ça
s'appuie sur ce qui est déjà décidé.
- Principe : mon temps est la ressource rare, donc ne doit m'arriver que ce que moi seul
  peux juger. Trois niveaux, du moins cher au plus cher :
  1. **La machine** vérifie ce qui se vérifie mécaniquement (tests, contrôles, le « fini
     quand » de la demande).
  2. **Le gestionnaire** revérifie ce que rendent les exécutants ; au besoin un agent
     neuf relit, parce que celui qui a fait le travail a tendance à le justifier.
  3. **Moi** : seulement ce qui demande mon jugement (est-ce ce que je voulais, est-ce
     bon). Je juge le résultat, en utilisateur, pas le travail.
- Ce que je regarde : le résultat lui-même, le compte rendu, le fichier d'état, et le
  journal parcouru (surtout les choix faits sans moi).
- Ce qui rend ça léger : le critère de fin est fixé à la demande, donc je sais quoi
  regarder ; je vérifie par sondage, avec une profondeur proportionnelle au coût d'une
  erreur ; et la réversibilité remplace une partie de la vérification (tout est dans git,
  rien d'irréversible ne part sans moi), donc une erreur non vue coûte peu.
- Corriger : la première fois, on corrige le résultat. Si ça se reproduit, on corrige la
  cause, dans cet ordre de préférence : une demande plus claire, puis un contrôle, puis
  en dernier une règle au bon étage. C'est le garde-fou « une idée n'entre que quand son
  absence a fait mal » appliqué.
- Signaux de dérive sans tout relire : la même erreur qui revient, et un fichier d'état
  ou des comptes rendus qui gonflent.
- **Décidé : mon curseur suit le risque.** Je regarde toujours ce qui est irréversible ou
  coûteux, le reste par sondage, plus serré au début d'un projet.
- **Mon dernier mot, sans exception, sur ce qui n'est pas vraiment réversible** :
  typiquement les bases de données et la configuration, dès que ça peut avoir un impact.
  Précision de Poto : « réversible » veut dire qu'on sait revenir à l'état d'avant par
  une commande connue. Git couvre le code et le texte, pas une base ni une configuration
  hors dépôt ; celles-là sont donc de mon côté, au même titre que les actes vers
  l'extérieur.

### Premier noyau (écrit)
- À ma demande, Poto a écrit une page de doc courte, pour moi : le noyau d'organisation
  des agents et les grands principes.
  [[Connaissances globales/Organisation des agents|Organisation des agents]].
  Elle ne reprend que la hiérarchie, les trois étages, le mur et six principes ; le reste
  (journal des décisions, fichier d'état, rangement, détail de la vérification) reste
  dans cette note en attendant d'être utile.
- Suite voulue : descendre dans chaque catégorie d'agents et leur organisation, pour les
  théoriser dans un premier temps (toujours sans rien construire).
- Schémas dans les notes : en Mermaid (bloc de code que Obsidian dessine, et qui reste du
  texte lisible par un agent). Le schéma de la page est passé de l'arbre en texte à
  Mermaid ; rendu non vérifié par Poto, à regarder dans Obsidian.

### Le gestionnaire de projet (en cours de théorisation)
- Ce qui est déjà acquis à son sujet : mon seul interlocuteur sur le projet ; il met ma
  dictée sous forme de demande et démarre ; il lance des exécutants et revérifie ce
  qu'ils rendent ; il est le seul à écrire l'état et le journal ; il range à chaque
  jalon ; il propose des règles vers le haut sans écrire dans le commun.
- Première question, qui conditionne le reste : fait-il le travail ou le fait-il faire ?
  Compromis vu par Poto : s'il fait tout lui-même, son contexte se remplit et il perd le
  fil sur une longue session ; s'il délègue tout, il perd le contact avec le réel et ne
  fait que relayer, et chaque passage de relais perd de l'information.
- À voir ensuite : une seule longue conversation ou une session par chantier ; un seul
  gestionnaire quand le projet mêle des métiers très différents.
- Ma question : le gestionnaire, c'est le Producer de YouTube ? Réponse de Poto, après
  lecture de `youtube_vault/Tools/Agents/Agent map.md` : non. Aujourd'hui la chaîne est
  moi → assistant → une session Producer par vidéo → workers, avec l'architecte à côté
  pour le projet lui-même (règles, prompts, outillage).
  - Le gestionnaire correspond à l'**assistant** : mon point d'entrée, qui tient le fil.
  - Le **Producer** est exactement la « session longue observable » que j'ai soulevée :
    une session par vidéo, qui garde son contexte, que je peux ouvrir et reprendre, et
    qui lance elle-même des workers sans mémoire.
  - L'**architecte** travaille sur le projet lui-même ; dans le nouveau schéma, son rôle
    se partage entre les étages communs (moi et Poto) et le gestionnaire. À discuter.
  - Conséquence : le schéma aurait un niveau intermédiaire, gestionnaire → session de
    chantier (longue, observable) → exécutants jetables. L'existant pratique déjà « le
    gestionnaire tient le fil et fait faire ».
- **Mon retour d'expérience YouTube, qui corrige ce qui précède** : après beaucoup
  d'analyses, d'essais et d'erreurs, il est souvent bien plus intéressant de laisser la
  session de chantier tenir beaucoup d'outils et faire beaucoup elle-même ; une session
  de gestionnaire au-dessus, ce sont des tokens gâchés qui n'apportent pas grand-chose ;
  la plupart du temps il vaut mieux s'adresser directement au Producer. Je veux une
  structure claire, propre et efficace, en pensant performances et coûts.
- Réponse de Poto : oui, trop d'indirection coûte réellement, et c'est à penser tout de
  suite parce que c'est structurel. Mon expérience mesurée prime sur son raisonnement
  (il n'a pas vu mes mesures). Mécanisme : chaque relais relit et résume (tokens payés
  deux fois), ajoute de l'attente, perd de l'information, et l'agent du dessus, sans les
  mains dans le travail, juge moins bien. Un niveau ne se justifie que par un contexte
  distinct, des droits différents ou du parallélisme ; un gestionnaire qui relaie n'en
  apporte aucun.
- Schéma révisé proposé : **moi → la session de chantier, qui fait l'essentiel → des
  jetables quand ça paie**. Le « gestionnaire de projet » n'est plus un agent posé
  au-dessus : c'est un rôle (fiche de poste + règles du projet + fichier d'état) que
  chaque session de chantier incarne. La continuité vient des fichiers, pas d'un agent.
  Ce qu'on perd sans gestionnaire au-dessus : l'arbitrage entre chantiers en parallèle et
  un point d'entrée unique ; à n'ajouter que le jour où ça manque.
- **Décidé : un coordinateur léger, pour le confort d'un point d'entrée unique, dont on
  surveille le coût.** S'il s'avère trop cher, on glisse vers l'usage direct de la
  session de chantier.
- **Contrainte posée par moi, à respecter dès le départ : la session de chantier est
  autonome en règles.** Je dois pouvoir lui donner des ordres directement sans rien
  perdre qui serait resté dans le contexte de l'agent d'entrée. Donc cet agent n'est pas
  vraiment au-dessus dans la hiérarchie : c'est un coordinateur ponctuel, utile surtout
  pour mener des choses en parallèle.
  - Formulation de Poto : le coordinateur est devant, pas au-dessus. Test : si on le
    retire, rien ne casse. Il ne détient donc aucune connaissance propre ; tout ce qu'il
    transmet est dans la demande ou dans les fichiers.
  - Vocabulaire à partir d'ici : **coordinateur** (ex-« gestionnaire »), **session de
    chantier**, **exécutants jetables**. Les passages plus haut qui disent
    « gestionnaire » sont à relire avec ça : ce qu'il faisait (mettre en forme la
    demande, revérifier, ranger) revient surtout à la session de chantier.
  - La page [[Connaissances globales/Organisation des agents|Organisation des agents]]
    est corrigée en ce sens.
- **Décidé : un état par chantier, écrit par sa session.** Le coordinateur le lit sans y
  écrire.
- Ma question : faut-il aller chercher les bonnes pratiques publiées, ou Poto en sait-il
  assez ? Réponse de Poto : ça vaut le coup, de façon bornée. Tout ce qu'il a avancé ici
  est du raisonnement tiré de son entraînement, jamais mesuré ; le domaine bouge vite ;
  et nos décisions sont structurelles, donc peu chères à confronter maintenant et chères
  à défaire plus tard. Limites : beaucoup de contenu en ligne est de l'opinion ou du
  marketing, seules comptent les sources de première main (retours d'équipes qui ont
  fait tourner des systèmes d'agents, doc Hermes) ; et mes propres mesures sur YouTube
  valent plus que n'importe quel article pour mon cas.
- **Recherche externe lancée (2026-12-11), en arrière-plan** : trois exécutants en
  parallèle confrontent nos décisions à des sources de première main, par thème
  (A architecture et orchestration, B contexte, règles et mémoire, C sécurité et accès,
  plus cinq questions factuelles sur Hermes). Ils rendent pour chaque décision un verdict
  avec citation exacte, et les oublis.
  - Les pages récupérées sont gardées sur disque, une seule récupération par page, pour
    ne pas marteler les services :
    `/home/tle/.hermes/profiles/poto/cache/research/agents-pratiques/` (un sous-dossier
    par thème, avec un `index.md`). C'est un cache, donc temporaire par nature.
  - **Résultats reçus et relus (2026-12-11)**, rangés dans
    [[Connaissances globales/Pratiques agents, confrontation aux sources|Pratiques agents, confrontation aux sources]].
    Vérifié par Poto : les 84 citations figurent dans les pages gardées, et celles de la
    doc Hermes figurent aussi dans la doc du dépôt officiel local. Les verdicts restent
    une lecture ; les sources penchent côté Anthropic.
  - En bref : rien n'est contredit. Mon retour d'expérience sur le coût du relais est
    confirmé par des mesures publiées. Quatre points à discuter : découper par contexte
    et non par type de travail ; beaucoup d'outils dans une session a un coût ; une fiche
    de poste serait un skill plutôt qu'un fichier toujours lu ; l'approbation à l'aveugle
    menace « l'agent prépare, j'appuie » appliqué partout.
  - **Réserve levée** : un sous-agent Hermes reçoit automatiquement les fichiers de
    règles du projet (`.hermes.md`, `AGENTS.md`), pas le `SOUL.md`. La demande n'a donc
    pas à les répéter.
  - Pour le mur : les profils Hermes ne sont pas une frontière de sécurité ; le backend
    Docker est une alternative au compte Unix séparé (terminal, fichiers et code passent
    dans le conteneur) ; l'app desktop sait se connecter à un backend ailleurs.

### Le rôle de développeur (en cours)
- Mon constat : il me manque un rôle, le **développeur du projet**, celui qui fabrique le
  projet. C'est l'équivalent de l'architecte sur YouTube (mal nommé : je l'avais démarré
  pour parler architecture). Je me demande s'il doit vivre au niveau du projet, avec ses
  spécificités. C'est important.
- Lecture de Poto :
  - La distinction est **fabriquer le projet / faire tourner le projet**. Sur YouTube :
    l'architecte change la façon dont les vidéos sont faites (règles, rôles, prompts,
    skills, outillage), le Producer fait des vidéos.
  - Ce n'est pas un niveau de plus : c'est une session de chantier avec une autre fiche
    de poste. Il vit au niveau du projet (il connaît son code et ses outils) et hérite de
    la fiche « développeur » de l'étage métier, celle que j'imaginais au début.
  - Ce qui justifie un rôle distinct, ce sont les **droits** : le développeur peut
    modifier la machine du projet (règles, prompts, outils), les sessions de production
    l'utilisent et proposent. C'est l'anti-dérive au niveau du projet, et la réponse à
    « qui écrit les règles du projet ». L'existant YouTube le fait déjà (pre-commit qui
    réserve des fichiers à l'architecte, rapports pour lui demander un changement).
  - Un projet purement logiciel n'a que ce rôle ; « produire » n'existe que si le projet
    est une machine qui sort des choses à répétition.
- **Décidé : une charge de production ne corrige pas le code ni la machine du projet.**
  Elle peut tourner en parallèle d'autres ; elle remonte les problèmes et laisse un
  développeur s'en occuper plus tard. Une charge lancée seule sur un sujet ne doit pas
  risquer de changer le fonctionnement du projet en cours de route.
- **Le développeur, lui, modifie** : quand je fais des essais, de vrais runs avec des
  charges de travail pour tester, c'est pour changer des choses, donc il édite le code,
  corrige et fait évoluer le projet.
- Remarque de Poto : comme pour le mur, cette frontière se tient par les droits, pas par
  une consigne (YouTube le fait déjà avec un contrôle au commit). Les problèmes remontés
  vont dans un fichier par signalement, que le développeur lit ; à préciser le jour venu.
- La page de doc est complétée en ce sens.

### L'approbation à l'aveugle (en cours)
- Le problème : mon accord ne protège que si je lis et comprends ce que j'approuve. Mon
  attention est limitée ; sollicité trop souvent, je finis par dire oui par réflexe.
  « Approbation partout » peut donc être moins sûr que des approbations rares et claires,
  pas seulement plus pénible.
- Sources (pages en cache) : Meta cite « a user blindly confirming a warning
  interstitial » comme mode d'échec et en conclut qu'il faut plusieurs couches de
  défense ; la doc sécurité de Claude Code prévoit une « prompt fatigue mitigation » ; la
  doc d'OpenAI Codex dit que le bac à sable « reduces approval fatigue », l'agent
  agissant librement dans la limite déjà approuvée.
- Lecture de Poto : c'est le mur qui permet d'approuver rarement. Dedans, l'agent agit
  seul parce que tout est contenu et réversible ; seul ce qui traverse me sollicite.
  L'objectif devient : des traversées **rares** et **lisibles**.
  - Rares : une demande d'accord qui revient souvent est un défaut à corriger, soit en
    l'ouvrant durablement si c'est sans risque, soit par un outil étroit qui ne fait
    qu'une chose (plutôt que de me faire valider un script libre à chaque fois).
  - Lisibles : ce que j'approuve se comprend en quelques secondes (ce qui va se passer,
    sur quoi, si ça se défait). Un script préparé par un agent que je lance sans le lire
    est une approbation à l'aveugle sous un autre nom ; c'est le point faible de
    « l'agent prépare, j'exécute ».
  - Graduées : (a) réversible et dans le mur, pas d'accord ; (b) traverse le mur mais se
    défait ou pèse peu, accord groupé ou outil étroit autorisé d'avance ; (c) irréversible
    ou lourd (publier, payer, supprimer, base ou configuration avec impact), accord
    explicite, un par un, jamais groupé.
- **Décidé : trois classes d'accord, mon attention est réservée à l'irréversible.** Pour
  le reste, on règle bien les comptes et les droits pour qu'aucun débordement ne soit
  possible par le système. Ça précise « l'agent prépare, j'appuie » : la règle ne vaut
  plus partout au même niveau. La page de doc est corrigée.

### Contexte de départ : développeur et charge de production (en cours)
- Ma réflexion à voix haute : la charge de chantier embarque des choses précises sur son
  fonctionnement, pas forcément utiles au développeur ; mais le développeur doit
  comprendre comment fonctionne la charge qu'il fabrique. Même contexte de départ, ou
  peut-on distinguer, et y a-t-il un intérêt ?
- Lecture de Poto : distinguer **savoir faire** et **savoir comment c'est fait**. Les
  procédures de production sont les consignes de la charge de production, mais pour le
  développeur ce sont des objets de travail : il les lit comme des fichiers quand il
  travaille dessus, il ne les charge pas comme ses propres consignes (sinon il risque de
  les suivre, et elles encombrent son contexte). Inversement, la production n'a pas
  besoin des règles de développement.
- Ce que ça donne : un **socle commun court** du projet, lu par les deux (ce qu'est le
  projet, où sont les choses, comment remonter un problème), puis **chaque rôle charge à
  la demande** ce que sa tâche réclame. La distinction ne demande aucun mécanisme en
  plus : elle découle du chargement à la demande. Ça règle aussi la forme de la fiche de
  poste (un skill).
- Accepté (« ok ») : socle commun court + skills par rôle chargés à la demande.
- Conséquence relevée par moi : « charge de travail » ou « charge de production » n'est
  plus le bon terme, puisque c'est un rôle avec sa fiche de poste : un agent générique
  qui travaille pour le projet. Il lui faut un nom. Propositions de Poto : **opérateur**
  (recommandé : fait tourner la machine que le développeur construit, vaut pour tout
  projet), producteur (colle à YouTube, moins à un autre projet), exploitant, ouvrier
  (va avec « chantier » mais se confond avec les exécutants jetables).
- **Décidé : le rôle s'appelle « opérateur »** (pendant de « développeur »). Page de doc
  mise à jour.
- Mon idée suivante : l'agent lui-même est défini par le skill qu'on lui donne, pas par
  une identité. Il faut donc un nom pour **l'agent généraliste du projet**, qui endosse
  le rôle d'opérateur ou de développeur selon le skill.
  - Lecture de Poto : un seul agent par projet, plusieurs rôles ; c'est « le même cerveau
    à plusieurs bureaux », en plus léger. Point à vérifier le jour venu : la différence de
    droits entre développeur et opérateur ne peut alors plus tenir à l'agent, elle doit
    tenir à la façon dont la session est lancée. Le coordinateur serait sans doute un
    troisième rôle du même agent ; à confirmer.
- **Mon schéma, retenu : l'équipier et ses manteaux.** Chaque équipier connaît le projet
  et son fonctionnement de base ; on lui donne un manteau de développeur quand il faut
  développer, d'opérateur quand il faut opérer. **Mêmes droits sur le projet** dans les
  deux cas. Nom de l'agent : **équipier**.
  - Correction de Poto sur lui-même : il avait dit que la frontière développeur /
    opérateur se tenait « par les droits, comme le mur ». C'était trop lourd. Il y a deux
    sortes de limites : **le mur** (sécurité, tenu par le système) et **la discipline à
    l'intérieur du mur** (le rôle, tenu par le manteau). Un opérateur qui corrige la
    machine n'est pas un problème de sécurité : tout est dans git, réversible et visible.
  - Reste que « remonter sans corriger » redevient une consigne, et qu'un agent a
    tendance à réparer ce qu'il croise. D'où la question ci-dessous.
  - Page de doc mise à jour (équipier, manteaux).
- **Décidé : le manteau d'opérateur + un tout petit contrôle** qui repère ou refuse une
  modification de la machine faite sous ce manteau, pour fluidifier les échanges.
- Noms en anglais (les consignes des agents seront sans doute en anglais) : « opérateur »
  donne *operator*, très bien. Pour « équipier », propositions de Poto : **teammate**
  (recommandé : traduction directe, un seul mot, banal ; à savoir, Claude Code emploie
  déjà *teammate* pour les membres d'une équipe d'agents, sens proche), *crew member*
  (deux mots, fait penser à l'outil CrewAI), *team member* (plus plat). Pour « manteau »,
  l'anglais a une expression toute faite : **hat** (*to wear the developer hat*).
- **Décidé : en anglais, *teammate* et *hat*** (*developer hat*, *operator hat*). Page de
  doc mise à jour.
- **Décidé : on découpe par contexte, pas par type de travail.** Critère pour lancer un
  exécutant jetable : le travail est séparable et son détail n'a pas besoin de revenir,
  seul le résultat compte ; jamais « parce que c'est un autre métier ». Cas typiques :
  grosse lecture ou recherche qui encombrerait le contexte, relecture par un agent neuf.
- **Décidé par moi : la spécialisation passe par les skills**, on garde le principe du
  manteau, **et chaque skill est associé à une puissance de modèle**, pour ne pas lancer
  un modèle trop gros inutilement. Nuance de Poto : la puissance du skill est un défaut ;
  celui qui lance monte d'un cran après un échec dû au modèle. C'est ce que fait déjà
  l'existant avec ses routes (rapide, moyen, profond).
- **Décidé : le manteau détermine aussi les outils chargés.** Ce que Hermes permet,
  d'après la doc du dépôt officiel local (version du 2026-12-08, lue par Poto) :
  - Les outils sont regroupés en *toolsets*. Une session se lance avec une liste de
    toolsets et des skills préchargés (`hermes chat --toolsets … --skills …`). Un manteau
    est donc une façon de lancer la session : un skill et des groupes d'outils.
  - Chaque profil a ses toolsets par défaut (`hermes tools`), et on peut en couper en
    cours de session (`/tools disable …`).
  - *Tool Search* : les outils rares ne sont chargés qu'à la demande, ce qui réduit le
    coût d'en avoir beaucoup. Déjà actif dans la session de Poto.
  - Limites : un skill ne donne ni ne retire d'outils (c'est l'inverse, un skill peut
    s'afficher ou non selon les outils présents), donc c'est au lancement que ça se
    règle. Un sous-agent hérite des outils de celui qui le lance, sans pouvoir en avoir
    plus ni qu'on lui en donne moins à l'appel, sauf à le router vers un autre profil.
  - Non vérifié : comment l'app desktop permet de choisir toolsets et skills au démarrage
    d'une session (la doc lue décrit la ligne de commande).
- Ma question : un sous-agent reçoit-il à chaque lancement un énorme bloc d'instructions
  avec tous les skills, d'où un gros gâchis de contexte ? **Mesuré par Poto** sur les
  trois sous-agents de la recherche (profil `poto`, 2026-12-11) :
  - Consignes reçues par un sous-agent : environ 13 600 caractères. Ni le `SOUL.md` de
    Poto ni sa mémoire n'y figurent.
  - Les skills n'y sont pas en entier : seulement un index d'une ligne par skill, environ
    3 300 caractères pour 41 skills. Le contenu d'un skill n'est lu que s'il est chargé.
  - Le plus gros coût fixe est ailleurs : les descriptions d'outils, 33 600 octets pour
    19 outils dans la session de Poto (le sous-agent en hérite, un peu moins ; non mesuré
    pour lui).
  - 95 à 97 % des tokens d'entrée des trois sous-agents ont été relus depuis le cache.
  - Conclusion : pas de gros gâchis, un petit. Les deux leviers sont ceux déjà décidés :
    peu de skills actifs par profil, et des outils resserrés par manteau.

### Le coordinateur (en cours de théorisation)
- Acquis : léger ; devant, pas au-dessus ; point d'entrée unique ; utile pour mener
  plusieurs chantiers en parallèle ; ne détient rien (si on le retire, rien ne casse) ;
  lit les états de chantier sans y écrire ; coût à surveiller. Sans doute un troisième
  manteau de l'équipier, à confirmer.
- Première question, qui définit sa nature : une fois un chantier lancé, à qui je parle ?
  Aiguilleur (il lance la bonne session avec le bon manteau, puis s'efface et ne revient
  que pour la vue d'ensemble) ou relais (tout passe par lui). L'existant YouTube permet
  déjà d'ouvrir une session Producer et de la reprendre (d'après sa carte des agents).
- **Décidé : le coordinateur est un aiguilleur.** Une fois le chantier lancé, je parle
  directement à sa session.
- Ma question : qui gère les problèmes dus au parallélisme ? Chaque chantier se plante
  dans son coin, le coordinateur m'alerte, ou on conçoit pour qu'il n'y en ait pas, sachant
  qu'on oubliera forcément quelque chose ? Réponse de Poto, en trois étages :
  1. **Prévenir par la structure ce qu'on connaît** : chaque chantier a son espace à lui
     (sa copie du projet, son état, son dossier de sortie), un seul écrivain par fichier
     partagé, la machine du projet en lecture pour les opérateurs. Il reste peu de choses
     vraiment partagées : la carte graphique (voix), les quotas des services, une
     bibliothèque commune.
  2. **Pour ces ressources partagées, c'est la ressource qui arbitre** (une file
     d'attente ou un verrou dans l'outil), pas les agents entre eux.
  3. **Pour l'imprévu : échouer proprement et visiblement, pas astucieusement.** Le
     chantier qui rencontre une anomalie s'arrête à un point sûr et l'écrit dans son état
     (« bloqué »), sans corriger ni contourner. Le coordinateur, qui lit les états, le
     voit et m'alerte avec les faits. Je décide ; le développeur corrige ensuite la
     cause, de préférence par la structure.
  - Comme chaque chantier est dans son espace et dans git, une collision coûte un
    travail à refaire, pas un dégât.
- **Décidé : devant un conflit, le coordinateur m'alerte et je décide.** Page de doc mise
  à jour (aiguilleur, alerte).
- **Décidé : le coordinateur est un troisième manteau de l'équipier**, pas un agent à
  part. Un projet a donc un seul agent, l'équipier, et trois manteaux : développeur,
  opérateur, coordinateur. Page de doc mise à jour.

## Questions ouvertes
1. Structure des agents de projet : plus rien d'ouvert sur les principes. Reste, si on
   veut : le rôle de Poto dans ce schéma ; qui tient le journal des décisions quand
   plusieurs chantiers tournent.
   Recherche externe : les quatre points sont traités.
   **Coordinateur et sessions de chantier, suite** : même question que pour l'état, pour
   les règles du projet et le journal des décisions (qui écrit).
   Vérifier : plus rien d'ouvert sur les principes.
   **Traité : l'exécutant « jetable » était une notion imparfaite.** Mon besoin d'une
   session qui dure et qu'on peut observer (le producteur YouTube sur une opération très
   longue, dont le contexte ne se perd pas et que je peux aller regarder) est couvert par
   la **session de chantier**. Les jetables restent pour les tâches courtes. D'après la
   description des outils Hermes, un sous-agent a une transcription consultable en
   direct et peut être repris ou réorienté ; non essayé.
2. Bonnes pratiques : les quatre sont validées. La 1 (outils, formats et arborescences
   standards) et la 2 (trouvable sans lire) sont à régler sur ce qui est confortable pour
   un agent, pas pour un humain ; la 3 et la 4 sont portées par les garde-fous.
   **Prochaine étape proposée par Poto** : dégager le plus petit noyau à mettre en œuvre
   (voir « Priorité absolue »), plutôt que d'ajouter des idées.
3. Sécurité : plus rien d'ouvert sur les principes. Le passage à l'acte reste à planifier
   (voir « Restera à traiter » ci-dessus).
4. Parqué : le test qui dit à quel étage va une règle (accord de principe : le plus haut
   étage où elle est vraie pour tout ce qui est en dessous).
5. Dérive des règles : largement couverte par « seuls moi et Poto écrivons dans le
   commun », les trois garde-fous et l'ordre de correction ci-dessus. À rouvrir si besoin.
6. Réglé : le « comment ça marche » pour moi passe par le fichier d'état du projet et des
   explications à la demande (voir le cadre « état »).
