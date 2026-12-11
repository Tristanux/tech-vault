# Mise en œuvre, étape 1 : le mur

**Chantier terminé le 2026-12-11, archivé.** Ce qui reste vrai est repris dans
[[Connaissances globales/Tooling|Tooling]], [[Connaissances globales/Poto|Poto]] et
[[Connaissances globales/Travailler avec des IA|Travailler avec des IA]] ; cette note garde
la demande et le déroulé.

À lire d'abord, dans cet ordre :
- [[Connaissances globales/Organisation des agents|Organisation des agents]] (une page).
- [[Connaissances globales/Travailler avec des IA|Travailler avec des IA]] : « Priorité
  absolue », « Le mur », « Constats vérifiés », « À vérifier à la mise en œuvre ».
- `~/projects/tooling/README.md`, surtout « New machine » : c'est presque la recette
  d'une installation neuve. Charger le skill `machine-tooling-admin`.

## Le but

Hermes et tous les agents tournent sous un compte Unix à eux, installés de zéro et
proprement. Mon compte `tle` ne garde que l'app desktop. Les agents ne peuvent plus lire
ma home ni mes données privées. Au passage, Hermes est configuré au plus juste. C'est
l'outillage de base sur lequel tout le reste sera monté.

## Fini quand

Chaque point se constate par une commande ou un essai, dont la sortie figure au compte rendu.
1. Depuis une session d'agent, lire `/home/tle` et le vault Perso est refusé par le
   système, et `sudo -n true` échoue.
2. Je parle à Poto depuis l'app desktop comme aujourd'hui, dictée et réponse parlée
   comprises ; `voice-check` et `versions-check` sont verts.
3. Poto lit et écrit ce qu'on lui a ouvert (outillage, vault tech, projets) et rien d'autre.
4. L'ancienne installation est intacte et peut être relancée telle quelle.
5. Le dépôt `tooling` et `Connaissances globales/Tooling.md` décrivent la nouvelle disposition.

## Les limites

- **Ne rien supprimer ni modifier dans l'ancienne installation** (`/home/tle/.hermes`)
  tant que je n'ai pas validé la nouvelle. Les deux vivent côte à côte.
- **Ne pas toucher au projet YouTube ni à ses profils** : ils restent sur l'ancienne
  installation jusqu'à leur tour. Seule exception décidée : son dossier est déplacé dans
  le dossier commun, sans changement de contenu ni de chemin.
- **Ce qui demande les droits administrateur** (créer le compte, régler des droits,
  changer un montage) : l'agent prépare une commande courte et expliquée, je la lance
  moi-même. Mon mot de passe ne passe jamais par la conversation. Le nouveau compte n'a
  pas `sudo`.
- **Les secrets** (clés des services) : c'est moi qui les place dans le nouveau compte.
  L'agent ne lit aucun `.env`.
- **Mes fichiers personnels ne bougent pas.** Le vault Perso n'est jamais lu ; on corrige
  seulement qui peut y accéder.
- **Le plus petit noyau** : un seul profil au départ, Poto. Pas de nouveau script, de
  nouvelle règle ni de nouvelle doc sans nécessité constatée.
- **Une modification à la fois**, vérifiée par une sortie réelle, puis committée.

## Les étapes

**0. Reconnaissance, en lecture seule.** Rien n'est modifié. L'agent rend un compte rendu
et attend mon feu vert. Il répond à :
- Comment l'app desktop, sous mon compte, se relie à un Hermes qui tourne sous un autre
  compte de la même machine. La doc décrit HTTP(S) et SSH, pas ce cas précis.
- Où tourne chaque morceau de la chaîne voix (micro, dictée, réponse parlée, carte
  graphique, correctif local de l'app) et ce qui doit passer sous le nouveau compte.
- Comment `/mnt/storage` est monté et comment le réserver à mon compte sans casser la
  synchronisation.
- Où doivent vivre les projets, le vault tech et l'outillage pour que le nouveau compte y
  travaille et que j'y accède aussi : deux ou trois dispositions, avec leur compromis.
- Ce qu'il propose de régler au plus juste dans Hermes (outils et skills actifs par
  profil, mode d'approbation, versions figées), sans rien appliquer.
- Ce qui, dans Hermes, écrit de la mémoire et des skills sans qu'on le demande, et
  comment le régler. Constaté le 2026-12-11 : pendant une seule discussion, deux skills
  et trois notes de mémoire sont apparus dans le profil `poto` sans que la session les
  ait écrits. Ma décision est que mémoire et skills font partie de la machine.

**0 bis. Sauvegarde, avant toute modification.** Une copie vérifiée, hors de ce disque,
des dépôts sans dépôt distant (vault tech, `tooling`, `youtube-channel`) et de
l'installation Hermes actuelle. L'agent propose où et comment à l'étape 0, je choisis ;
la restauration d'au moins un fichier est essayée avant de continuer.

**1. Créer le compte** des agents. Commande préparée, lancée par moi.

**2. Installer Hermes de zéro** sous ce compte, à la version figée dans `versions.lock`,
avec le seul profil Poto.

**3. Relier l'app desktop** au nouveau Hermes et tenir une conversation.

**4. Rétablir la voix** : dictée et réponse parlée.

**5. Ouvrir les accès décidés** à l'étape 0, et fermer `/mnt/storage`, `/mnt/windows`,
`/mnt/winapps` et `/mnt/fedora2` aux autres comptes.

**6. Vérifier les cinq points de « Fini quand »** depuis une session du nouveau Poto, et
rendre compte.

**7. Seulement après ma validation** : proposer, à part, le retrait de l'ancienne
installation et le passage de YouTube.

## Le compte rendu attendu à chaque étape

Le résultat en une phrase ; ce qui est vérifié (avec la sortie) et ce qui est supposé ; ce
qui n'a pas marché ; ce qui m'attend, avec les chemins à ouvrir.

## Confirmé par moi

- Installation minimale : un seul profil au départ (Poto). On reconstruit le reste
  tranquillement ensuite ; YouTube viendra plus tard.
- Une sauvegarde est un préalable (étape 0 bis).
- L'ancienne installation est gardée intacte jusqu'à ma validation de la nouvelle.
- Le nouveau compte s'appelle `agents`.
- L'exécutant est une session de Poto dédiée à ce chantier, sur l'installation actuelle.
- On repart de quasiment zéro, au plus juste dès l'installation : sans les skills fournis
  par Hermes (installation « à blanc », qui tient aussi aux mises à jour). Les autres
  reviennent un par un, sur besoin constaté. Skills de départ :
  - `hermes-agent`, dans sa version d'origine, sans les retouches locales ;
  - `machine-tooling-admin`, qui reprend les leçons propres à la machine (voix, carte
    graphique) tirées de l'ancien `hermes-agent` ;
  - `obsidian` et `thinking-partner-conversation`.
  `blocked-page-recovery`, `grounded-citations` et `systematic-debugging` (fournis par
  Hermes, surtout utilisés pour YouTube) reviendront avec YouTube.
- Outils gardés : fichiers, terminal, exécution de code, web, navigateur, vision, skills,
  mémoire, questions, délégation, recherche dans les sessions (plus ceux de l'app
  desktop, automatiques). Coupés : génération d'images, contrôle du bureau, tâches
  planifiées, connexion de comptes, liste de tâches. `tts` : à garder seulement si la
  réponse parlée de l'app en dépend (à vérifier à l'étape 0).
- Hermes ne gère plus mémoire et skills tout seul : relecture automatique en arrière-plan
  coupée (`/refine` reste possible à la main) et entretien automatique des skills
  (curator) coupé. Mémoire et skills changent seulement en conversation, explicitement,
  selon les besoins. Constat qui l'a motivé : sur 205 écritures de skills dans `poto`,
  191 venaient de cette relecture. Mesurer la taille du prompt avant et après pour
  constater le gain.
- Disposition : un dossier commun neutre, partagé entre `tle` et `agents` par un groupe
  (droits hérités automatiquement), contenant tout `~/projects`, tout `~/docs` et tout `~/media` (résultats vidéo YouTube). Les deux
  homes y pointent par les mêmes liens, donc mêmes chemins des deux côtés. Le reste de ma
  home s'ouvre au cas par cas, plus tard. Emplacement : `/home/workshop`, groupe `workshop`
  (même sous-volume que les homes, donc déplacement instantané). `youtube-channel` y part
  aussi, contenu et chemins inchangés grâce au lien ; ses agents restent sur l'ancienne
  installation, et je n'y retouche pas avant que tout soit refait au propre.
- Accès ponctuel à ma home : Poto prépare et je lance, ou je lui donne le fichier (chat ou
  dossier commun). Pas de dossier ouvert temporairement, pas de Poto admin sous `tle`.
- Kokoro et Phonon passent sous `agents` (reconstruits depuis le lock) : mon compte ne
  garde que le navigateur.
- Mode d'approbation du nouveau Poto : `smart`.
- Interface Syncthing protégée par un mot de passe (mis par moi, constaté le 2026-12-11).
- J'ai fait moi-même une copie de `~/projects` et `~/docs` avant le déplacement.
- Fermés aux autres comptes à l'étape 5, avec `/mnt/storage` : `/mnt/windows` et
  `/mnt/winapps` (options NTFS dans `/etc/fstab`), et `/mnt/fedora2` (bibliothèque Steam,
  droits Linux à la racine). Raison : un agent qui peut modifier un programme que je lance
  franchit le mur par moi.

## Suivi du chantier

L'agent tient ici, en place, l'état du chantier : en cours, ensuite, bloqué ou en attente
de moi.

- **Étape 0 faite et validée (2026-12-11).**
- **Étape 1 faite (2026-12-11)** : compte `agents` (uid 1001) créé, seul dans son groupe
  (pas `wheel`), home `/home/agents` en `700`, services autorisés hors session
  (`Linger=yes`). Le refus de `sudo` depuis une session d'agent sera constaté à l'étape 6.
  Ensuite : étape 2, installer Hermes sous `agents`.
- **Étape 2 faite (2026-12-11)** : Hermes `2e0157dd` sous `agents`, Blank Slate, profil
  par défaut = Poto (aucun autre profil), réglages décidés appliqués, skills
  `hermes-agent` et `obsidian` identiques à l'original. Prompt système 14,4 → 8,1 Ko
  (index des skills 3,3 → 0,2 Ko) ; schémas d'outils inchangés (31,6 Ko). Test : répond
  « Poto », `id` = `agents`. Piège rencontré : `install.sh --non-interactive` sème tous
  les skills fournis avant que Blank Slate pose le marqueur ; corrigé par
  `hermes skills opt-out --remove` puis recopie des deux skills. Pas encore portés : nos
  deux skills, la mémoire de départ, le plugin de délégation.
- **Hors étape** : copie figée des données brutes (conversations de tous les profils,
  journaux, mémoire, skills, historiques git, sessions Claude Code YouTube ; sans
  secrets) dans `/home/agents/archive/hermes-2026-12-11`. Une seconde copie est à faire
  à la bascule.
- **Étape 3 faite (2026-12-11)** : gateway d'`agents` en service utilisateur, interface
  sur `127.0.0.1:9129`, annoncée comme `http://agents.localhost:9129` avec identifiant
  et mot de passe (connexion depuis Brave sous `tle` constatée par moi). Raison : sur une
  adresse `127.0.0.1` seule, Hermes n'accepte que le lien à usage unique, et seulement
  depuis un navigateur du même compte Unix ; un nom non-`127.0.0.1` active la page de
  connexion. Cette disposition est définitive, pas transitoire.
- **Dossier commun fait (2026-12-11, avancé avant la voix qui a besoin de `tooling`)** :
  groupe `workshop` (`tle`, `agents`), `/home/workshop` en `2770` avec ACL par défaut
  du groupe, `projects`, `docs`, `media` déplacés, liens dans les deux homes. Constaté :
  git fonctionne sur les trois dépôts et les copies de travail YouTube ; le gateway
  d'`agents` a le groupe. Ma session `tle` ne l'aura qu'après reconnexion.
- **Disques (étape 5, avancée avant le redémarrage)** : `/etc/fstab` (sauvegarde
  `/etc/fstab.bak-20261211`) avec `uid=1000,gid=1000,umask=077` sur les trois NTFS,
  racine de `/mnt/fedora2` à `tle` en `700`. Syncthing : « Ignore Permissions » sur le
  dossier synchronisé avant, pour ne pas propager le changement de droits.
- **Redémarrage et test du mur faits (2026-12-11)**. Constaté depuis le nouveau Poto :
  `id` = `agents` + `workshop` ; gateway `active` et `enabled` ; refus sur `/home/tle`,
  `/mnt/storage`, le vault Perso et `/mnt/windows` ; `sudo -n true` refusé (exit 1) ;
  lecture du dossier commun et git OK. Écriture croisée : fichier créé par `agents`
  (`rw-rw----`, groupe `workshop`), modifié puis supprimé par `tle`. Disques montés en
  `700` à `tle` ; Syncthing sans erreur. Point 1 de « Fini quand » tenu ; point 3 tenu
  pour ce qui est ouvert.
- **Étape 4 en cours** : outillage voix adapté (`tooling` 87c5f4b : un Hermes sans profil
  nommé, et le bundle de l'interface navigateur `dist-webapp` vérifié et reconstruit par
  `voice-repatch`). Reconstruction sous `agents` en deux scripts, passation des voix
  Kokoro/Phonon sur les mêmes ports.
  Fait : whisper, Phonon, Kokoro reconstruits sous `agents` depuis le lock ; voix de `tle`
  arrêtées et désactivées, celles d'`agents` actives sur 8880/8882 ; correctif micro dans
  `dist-webapp` (tests sautés : pas d'outils de dev Electron sous `agents`, même correctif
  sur le même commit, testé le 2026-12-08). `voice-check` vert sous `agents` (Kokoro
  synthétise, whisper transcrit l'échantillon en 4,3 s, gateway sur `hermes-stt`) ;
  `versions-check` OK hors Kdenlive (absent sous `agents`, normal : il viendra avec
  YouTube). Outillage corrigé au passage (`tooling` a01f49a, fe03e49, 7204217). Réponse
  parlée constatée par moi dans le navigateur après `tts.openai.api_key local` (le
  fournisseur exige une clé, les serveurs locaux n'en vérifient aucune).
- **Skills et mémoire portés (2026-12-11)** : `thinking-partner-conversation` (15,2 → 2,1
  Ko) et `machine-tooling-admin` (23,4 → 4,5 Ko) réécrits pour la nouvelle disposition,
  mémoire réécrite (3,2 → 2,2 Ko), sans référence à un projet en particulier : la base
  reste générique. Écritures de mémoire et de skills soumises à mon accord
  (`memory.write_approval` et `skills.write_approval`), à revoir si l'interface déplaît.
- **Doc à jour (2026-12-11)** : README de `tooling` (qui tourne où, recette « nouvelle
  machine » de l'installation légère) et `Tooling.md` ; `profiles-snapshot` copie aussi
  mémoire et skills, avec contrôle anti-secret ; `versions-check` traite Kdenlive comme
  optionnel par compte.
- **Étape 6 faite (2026-12-11), en attente de ma validation.** Constaté :
  1. depuis le nouveau Poto, `/home/tle`, le vault Perso et `sudo` refusés ;
  2. `voice-check` tout vert (dernière dictée passée par whisper), réponse parlée constatée
     par moi, `versions-check` « ALL PINNED » ;
  3. Poto lit et écrit le dossier commun, vault et git compris ; écritures de mémoire et
     de skills soumises à accord, relecture et entretien coupés ; prompt système 11 Ko ;
  4. ancienne installation : même commit, seul le correctif micro, ses 7 profils, son
     gateway et son interface (9119) tournent. Réserves : ses voix passent désormais par
     les services d'`agents` (relance autonome : réactiver les unités de `tle`), et la
     session de Poto du chantier a écrit dans les skills et la mémoire de son profil ;
  5. README de `tooling` et `Tooling.md` à jour.
  Incident : la première copie de sauvegarde a affiché la clé de signature de
  l'interface ; rapport effacé, clé régénérée, `profiles-snapshot` masque désormais ces
  valeurs (`tooling` dcc1b81) ; première copie de Poto committée (032b384).
- **Validation différée, par choix** : je travaille d'abord avec le nouveau Poto ; quand
  j'ai confiance, c'est lui qui mène l'étape 7 (retrait de l'ancienne installation, avec la
  liste ci-dessous, puis passage des autres projets). Tout ce qui touche à `/home/tle`
  (anciennes voix, `~/.hermes`, seconde copie des données brutes) est hors de sa portée :
  il prépare un script, je le lance sous mon compte.
- **Validation donnée, étape 7 en cours (2026-12-11)** : Hermes passé en `v1.0.2` sous
  `agents` (vérifié, figé, `tooling` 84dd2c6) ; catégories de skills vides retirées.
  Décision : l'ancienne installation est arrêtée maintenant, YouTube en pause jusqu'à sa
  reconstruction sous `agents`. Retrait en deux temps : (1) arrêt réversible + suppression
  des anciennes voix (`/home/workshop/retire-old-hermes-step1.sh`, lancé par moi) ;
  fait le 2026-12-11 (port 9119 fermé, aucun processus Hermes sous `tle`, voix
  d'`agents` vertes ; script supprimé) ; (2) quelques jours après : seconde copie des données brutes, suppression de
  `/home/tle/.hermes`, anciens profils retirés de `tooling/profiles/`, port standard.
- **Étape 7 faite (2026-12-11)** : second temps passé (script lancé par moi). Secrets de
  l'ancienne installation (`.env` par profil, `auth.json`) remis à `agents` dans
  `~/old-hermes-secrets` (700), pour la reconstruction de YouTube ; seconde copie des données
  brutes dans `~/archive/hermes-2026-12-11-final` (490 Mo, sans secrets, code ni binaires) ;
  `/home/tle/.hermes` supprimé ; anciens profils retirés de `tooling/profiles/` (751616e) ;
  interface sur le port standard de Hermes, `http://agents.localhost:9120`. **Migration
  terminée** ; reste le passage de YouTube, chantier à part.
- **0 bis reportée par moi** : la sauvegarde se décide une fois l'organisation stable,
  sous le nouveau compte.
- Mesure de départ (`hermes -p poto prompt-size`) : prompt système 14,4 Ko dont index
  des skills 3,3 Ko ; schémas d'outils 32,8 Ko (19 outils).

### À boucler à la fin (étape 7)
- Port 9129 : choisi seulement pour cohabiter avec l'ancien gateway (9119). Au retrait de
  l'ancienne installation, revenir à un seul port standard et mettre à jour
  `webapp.public_url` en même temps.
- Retirer sous `agents` les `DESCRIPTION.md` de catégories vides laissés par le retrait
  des skills fournis (`~/.hermes/skills/<catégorie>/`).
- `/tmp` : rien à faire, vidé au redémarrage (archive constatée côté `agents` avant).
- Seconde copie des données brutes à la bascule.
- `tooling/profiles/` : `profiles-snapshot` ne se lance plus que sous `agents` (il copie
  désormais aussi mémoire et skills). Au retrait, supprimer les dossiers des anciens
  profils de `tle` (ils restent dans l'historique git).
- Supprimer sous `tle` les anciennes copies de la voix (`~/tools/kokoro-venv`,
  `phonon-venv`, `whisper.cpp`, `models`, `~/.cache/huggingface` : environ 23 Go) et ses
  unités désactivées, une fois la nouvelle installation validée.
