# Organisation des agents

Le noyau de départ : qui fait quoi, et les grands principes. Tout ce qui suit est décidé
sur le principe (2026-12-11). **Rien n'est encore construit** : l'existant (projet YouTube,
profils Hermes) ne suit pas ce schéma. Le raisonnement et le détail sont dans
[[Connaissances globales/Travailler avec des IA|Travailler avec des IA]].

## Qui parle à qui

```mermaid
flowchart TD
    Moi["Moi<br>décide, juge le résultat"]
    Poto["Poto<br>à côté de moi, hors des projets<br>réfléchir, outillage, quotidien"]
    Coordinateur["Coordinateur de projet<br>point d'entrée léger, facultatif"]
    Chantier["Session de chantier<br>fait l'essentiel, autonome"]
    Executants["Exécutants<br>jetables, lancés pour une tâche"]
    Moi --- Poto
    Moi -->|par le point d'entrée| Coordinateur
    Coordinateur -->|demande| Chantier
    Moi -->|ou directement| Chantier
    Chantier -->|demande| Executants
```

- L'**équipier** est l'agent généraliste du projet : il connaît le projet et son
  fonctionnement de base. Une **session de chantier** est un équipier au travail sur un
  chantier (une vidéo, une fonctionnalité). Elle tient ses outils, fait l'essentiel
  elle-même et se suffit : je peux lui parler directement sans rien perdre.
- L'équipier endosse un **manteau** selon le besoin. **Développeur** : il construit et
  modifie la machine du projet (code, règles, prompts, outils). **Opérateur** : il fait
  tourner la machine ; s'il bute sur un problème, il le remonte et ne touche pas au
  fonctionnement du projet en cours de route (un petit contrôle le vérifie). Un manteau
  est une fiche de poste chargée à la demande, pas une identité ; les droits sur le
  projet sont les mêmes. En anglais, pour les consignes des agents : *teammate*,
  *developer hat*, *operator hat*.
- Le **coordinateur** est le troisième manteau de l'équipier (*coordinator hat*). Il
  n'est pas au-dessus, il est devant : un point d'entrée unique et de
  quoi mener plusieurs chantiers en parallèle. C'est un aiguilleur : il lance la bonne
  session avec le bon manteau, puis je parle directement à celle-ci. Il lit les états
  des chantiers et m'alerte quand l'un est bloqué ; il ne décide pas à ma place. Rien
  d'essentiel ne vit dans son seul contexte ; si on le retire, rien ne casse. Son coût
  est à surveiller.
- Une **demande** descend : le but, à quoi on voit que c'est fini, les limites.
- Un **compte rendu** remonte : le résultat, ce qui est vérifié ou supposé, ce qui n'a
  pas marché, ce qui m'attend.
- Un exécutant n'a jamais plus de droits que celui qui l'a lancé, et il n'écrit pas dans
  les fichiers communs : chaque fichier partagé a un seul écrivain.

## Où vivent les règles

Trois étages, chacun hérite du précédent. Une règle va à l'étage le plus haut où elle
reste vraie pour tout ce qui est en dessous.

| Étage | Contient | Qui écrit |
|---|---|---|
| 1. Moi | Qui je suis, comment me parler | Moi et Poto |
| 2. Le métier | Une fiche de poste par domaine (technique, documentaire) : ma manière de travailler. Vides pour l'instant | Moi et Poto ; les agents de projet proposent |
| 3. Le projet | Code, outils, particularités | Le développeur du projet ; l'opérateur remonte les problèmes |

## Le mur

- Moi seul d'un côté, tous les agents de l'autre, Poto compris.
- Tout est fermé par défaut ; on ouvre à chacun ce dont il a besoin.
- Le mur est tenu par le système (comptes, droits), pas par des consignes : un agent ne
  peut pas déborder de ce qu'on lui a ouvert.
- Dans le mur, l'agent agit seul : tout y est contenu et réversible.
- Mon accord est réservé à ce qui est irréversible ou lourd : publier, payer, envoyer,
  supprimer, toucher une base de données ou une configuration avec impact. L'agent
  prépare, j'appuie, un par un. Une demande d'accord qui revient souvent est un défaut à
  corriger, pas une habitude à prendre.

## Les principes

1. **Je lâche le comment, je garde le quoi et le « est-ce bon ».** Je juge le résultat,
   pas le travail.
2. **Un agent repart de zéro à chaque session.** Ce qui doit durer est écrit dans son
   environnement, pas expliqué une fois.
3. **Une consigne n'est pas une limite.** Ce qui doit être garanti l'est par le système
   ou par un contrôle.
4. **Le banal plutôt que l'original.** Des outils, formats et arborescences standards, où
   chaque chose se trouve sans avoir à tout lire.
5. **Rien n'entre tant que son absence n'a pas fait mal.** Ce qui est chargé en permanence
   tient sur une page, en ordre de grandeur : pour ajouter, on retire.
6. **On corrige le résultat d'abord.** Si l'erreur revient, on corrige la cause : une
   demande plus claire, puis un contrôle, et en dernier une règle.
