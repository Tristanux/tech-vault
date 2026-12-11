# Linux

## Variables d'environnement

`env` => lister les variables 
`export MY_ENV` => pour la session terminal en cours
Persistance :
* ~/.bashrc -> au lancement d'un terminal
* ~/.bash_profile -> au log
* /etc/environment -> system
* /etc/profile -> system
## Users

Créer un user : `useradd user`
Voir les users : `cat /etc/passwd`
Voir le home : `echo ~username`
Supprimer un user : `sudo userdel username`

Créer un group : `groupadd user`
Voir les groupes : `cat /etc/group` ou `groups`
Voir à quel groupes appartient un user : `id -gn` ou `groups user`

Changer owner : `chown group:user file ` 

# Terminal

## Kitty
[Installalion](https://sw.kovidgoyal.net/kitty/).
Bouffe ~100mb de RAM et de VRAM pour chaque fenêtre... A la limite la RAM ça peut aller, j'ai de la marge, mais la VRAM on en a besoin !

## Foot
[Simple et efficace !](https://codeberg.org/dnkl/foot)
Conf (à créer 1er installalion) ~/.config/foot/foot.ini.

## Tmux
Multiplexer, pour avoir des sessions, fenêtres et panneaux dans un terminal.
https://github.com/tmux/tmux/wiki
Commandes : https://linuxize.com/cheatsheet/tmux/

## Herdr

Multiplexer, fortement inspiré de tmux, plus moderne et user friendly, avec workspaces et agents IA supportés nativement.
https://herdr.dev/
Commandes : https://herdr.dev/docs/configuration/#keybindings
## Zsh
Remplace bash, compatible puissant et configurable. Peut être un peu plus relou à utiliser...
Bien plus complet, y compris sur des trucs de base (key bindings) avec [Oh My Zsh!](https://github.com/ohmyzsh/ohmyzsh)

### Thème
[PowerLevel10K](https://github.com/romkatv/powerlevel10k), beau, performant et configurable.
Un seul défaut : affiche le contexte (user@host) que en remote (ssh). Sauf que le travaille souvent dans dans une sandbox, pas remote, et c'est pratique de voir en un coup d'oeil.
Pour changer ça, dans `~/.p10k.zsh`, chercher le bloc `typeset -g POWERLEVEL9K_LEFT|RIGHT_PROMPT_ELEMENTS` et ajouter `host`.
Ou alors supprimer la ligne `typeset -g POWERLEVEL9K_CONTEXT_{DEFAULT,SUDO}_{CONTENT,VISUAL_IDENTIFIER}_EXPANSION=`
# Fan control

Avec mon GPU AMD, par défaut le ventilo ne tourne quasiment pas, malgré la config du BIOS... du coup ça surchauffe vite. Et y a pas le logiciel "Adrenalin" qui permet de tout bien configurer sur Linux.
Voici les solutions trouvées.
## CoreCtrl

[Bon petit logiciel](https://github.com/openfnord/corectrl), simple et efficace.
Problème : obligé de le lancer via un GUI qui bouffe 2-300Mb de VRAM.

## CoolerControl

[Logiciel assez complexe](https://docs.coolercontrol.org/getting-started.html), qui tourne avec un service léger systemctl en background.
On peut le controler depuis une [UI Web](http://localhost:11987/#/).

# Flatpak

Lister les applications installées : `flatpak list --app`
Versions d'une app : `flatpak remote-info --log flathub com.stremio.Stremio`
Update une app à une version spécifique :  `sudo flatpak update --commit=<commit_code> com.stremio.Stremio`

# Fedora
## Raccourcis

Fichiers "xxx.desktop" par défaut :
- global : _/usr/share/applications_
- user _~/.local/share/applications_
## Repos packages

/etc/yum.repos.d/file.repo

## Applications par défaut

Tout simplement dans les settings KDE !

# Logiciels pratiques

## AppImageLauncher

https://appimagelauncher.com/
Permet de simplifier l'intégration des AppImages : quand on la lance pour la première fois, il propose de l'intégrer.
- placer dans ~/Applications, comme ça on ne cherche pas ses apps
- enregistrer l'app en tant qu'application desktop, avec raccourci