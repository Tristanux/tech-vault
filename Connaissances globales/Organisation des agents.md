# Organisation des agents

Le noyau : qui fait quoi, et les grands principes. Décidé sur le principe le 2026-12-11.
**Construit : le mur** (2026-12-11). Le reste ne l'est pas encore ; le projet YouTube,
en pause, sera reconstruit selon ce schéma. Le détail et les raisons sont dans
[[Connaissances globales/Travailler avec des IA|Travailler avec des IA]].

## Qui parle à qui

```mermaid
flowchart TD
    Moi["Moi<br>décide, juge le résultat"]
    Socrate["Socrate<br>à côté de moi, hors des projets"]
    Coordinateur["Équipier, manteau de coordinateur<br>point d'entrée, facultatif"]
    Chantier["Équipier en session de chantier<br>manteau de développeur ou d'opérateur"]
    Executants["Exécutants jetables"]
    Moi --- Socrate
    Moi --> Coordinateur
    Coordinateur -->|lance| Chantier
    Moi -->|ou directement| Chantier
    Chantier -->|lance| Executants
```

- **Socrate** : m'aide à réfléchir, tient mon outillage et mon quotidien. Hors des projets.
- **L'équipier** (*teammate*) : l'unique agent d'un projet. Il connaît le projet et
  endosse un **manteau** (*hat*) selon le besoin. Un manteau est un skill et des outils
  choisis au lancement, pas une identité ; les droits sur le projet sont les mêmes.
  - **Développeur** : construit et modifie la machine du projet (code, règles, outils).
  - **Opérateur** : fait tourner la machine. Devant un problème, il le remonte sans
    toucher au fonctionnement du projet ; un petit contrôle le vérifie.
  - **Coordinateur** : aiguilleur placé devant, pas au-dessus. Il lance la bonne session,
    lit les états des chantiers et m'alerte quand l'un est bloqué. Il ne détient rien et
    ne décide pas à ma place : si on le retire, rien ne casse. Il sert aux runs en
    parallèle, pas à relayer un run seul ; option à valider sur une mesure de son coût.
- **La session de chantier** : un équipier sur un chantier (une vidéo, une
  fonctionnalité). Elle fait l'essentiel elle-même et se suffit : je lui parle directement.
- **Les exécutants jetables** : lancés quand un travail est séparable et que seul son
  résultat compte. Ils rendent compte à qui les a lancés et n'écrivent pas dans les
  fichiers communs : chaque fichier partagé a un seul écrivain.

## Où vivent les règles

Trois étages, chacun hérite du précédent. Une règle va à l'étage le plus haut où elle
reste vraie pour tout ce qui est en dessous. Un étage peut préciser celui du dessus,
jamais le contredire : en cas de conflit, l'étage supérieur gagne et le conflit m'est
signalé.

| Étage | Contient | Qui écrit |
|---|---|---|
| 1. Moi | Qui je suis, comment me parler : [[Connaissances globales/Working with me|Working with me]], la source de vérité (en anglais) ; les agents en lisent une copie, `/home/workshop/AGENTS.md` | Moi et Socrate |
| 2. Le métier | Une fiche de poste par domaine, sous forme de skill. Vides pour l'instant | Moi et Socrate ; les équipiers proposent |
| 3. Le projet | Un socle commun court, puis ce que chaque manteau charge à la demande | Le développeur ; l'opérateur remonte |

## Le mur

- Moi seul d'un côté, tous les agents de l'autre, Socrate compris.
- Fermé par défaut ; on ouvre à chacun ce dont il a besoin.
- Tenu par le système (comptes, droits), pas par des consignes.
- Dans le mur, l'agent agit seul ; ce qui demande mon accord est la règle 3 de
  [[Connaissances globales/Working with me|Working with me]].

## Les principes

1. **Je lâche le comment, je garde le quoi et le « est-ce bon ».**
2. **Un agent repart de zéro à chaque session** : ce qui doit durer est écrit, pas dit.
3. **Une consigne n'est pas une limite** : ce qui doit être garanti l'est par le système
   ou par un contrôle.
4. **Le banal plutôt que l'original** : outils, formats et arborescences standards.
5. **Rien n'entre tant que son absence n'a pas fait mal** ; ce qui est chargé en
   permanence tient sur une page, et pour ajouter on retire.
6. **On corrige le résultat d'abord**, puis la cause si l'erreur revient : une demande
   plus claire, un contrôle, et en dernier une règle.
