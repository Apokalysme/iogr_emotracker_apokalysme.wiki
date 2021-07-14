# Tracker Automatique d'Items

## Sommaire

0. [Présentation du Tracker Automatique d'Items](#presentation-du-tracker-automatique-d-items)
1. [Snes9x-rr (LUA)](#snes9x-rr-LUA)
2. [Snes9x-rr (qusb2snes)](#snes9x-rr-qusb2snes)
3. [BizHawk - LUA](#bizhawk---lua)
4. [BizHawk - QUsb2Snes](#bizhawk---qusb2snes)
5. [RetroArch](#retroarch)
6. [SD2SNES](#sd2snes)
7. [SNES Mini](#snes-mini)

## Présentation du Tracker Automatique d'Items

<p>Le Tracker Automatique d'Items est compatible uniquement avec le [Tracker d'Items](Tracker-d'Items).

<p>Voici ce que le Tracker Automatique d'Items est capable de tracker :

* <u>Obtention des objets :</u> à chaque fois que vous obtenez un objet
* <u>L'utilisation des items:</u> à chaque fois que vous utilisez un objet dont l'utilisation peut être marquée
* <u>Joyaux de feu (Red Jewels) donnés au Joallier :</u> à chaque fois que vous utilisez un Rubis de feu ou que vous parlez au Joallier et choisissez de lui donner les Rubis de votre inventaire
* <u>Les Statues Hexades (Mystic Statues) nécessaires pour terminer la seed :</u> Lorsque vous parlez à l'instituteur à Cap Sud (South Cape)
* <u>L'obtention des Statues Hexades :</u> à chaque fois que vous obtenez une statue
* <u>La combinaison d'Hieroglyphes :</u> Lorsque vous donnez le Journal du père de Paul (Father's Journal) au Guide de la Pyramide
* <u>L'emplacement de Kara :</u> Si vous lisez la lettre de Luc ou que vous vous rendez dans la salle où elle se trouve
* <u>Le sauvetage de Kara :</u> Dès que vous utilisez la Poussière Magique sur la painture
* <u>Les compétences de Paul et Chrysaor (Will et Freedan) :</u> à chaque fois que vous obtenez une compétence chez Gaia, et lorsque vous avez utilisé le Joyau de Lumière et les 2 Joyaux des Ténèbres (Light Jewel et les 2 Dark Jewels)
* <u>Les statistiques de Will :</u> Dès que vous récupérez des orbes de stats en nettoyant une salle ou en utilisant les items qui augmentent les statistiques

<p> Dans les parties ci-dessous vous trouverez toutes les explications pour utiliser le Tracker Automatique d'Items dans les différents cas possibles.

## Snes9x-rr (LUA)

<p>Le Tracker Automatique ne fonctionne qu'avec Snes9x-rr à partir de la version 1.54.

<p>Voici où trouver les versions compatibles :

* Vous pouvez trouver Snes9x-rr version 1.54 dans le dossier "C:\Program Files (x86)\EmoTracker\Connectors\snes9x"
* Vous pouvez trouver les versions les plus récentes sur la [Page GitHub de Gocha](https://github.com/gocha/snes9x-rr/releases).

<b><u>ATTENTION</u> : seule la version en 32bits de Snes9x-rr est compatible avec le Tracking Automatique !!!</b>

<ol>
<li>Démarrer EmoTracker sur le Tracker d'Items</li>
<li>Activer le LUA dans EmoTracker en faisant un clic-droit sur l'icone de robot (l'icone deviendra jaune)</li>
<img src=https://www.dropbox.com/s/mz1r0aliyjhnhwy/ItemsAutotracker_EmoTrackerStartLua.png?raw=1></img>
<li>Démarrer l'émulateur Snes9x-rr et lancer la seed</li>
<li>Démarrer le script LUA pour la connexion avec EmoTracker (l'icone de robot d'EmoTracker passera au bleu)</li>
<img src=https://www.dropbox.com/s/kav8n44iz3yy07f/ItemsAutotracker_Snes9x-rr_Lua1.png?raw=1></img>
<img src=https://www.dropbox.com/s/d15o1z2vlsspcxm/ItemsAutotracker_Snes9x-rr_Lua2.png?raw=1></img>
<li>Le Tracker Automatique d'Items est prêt</li>
</ol>

## Snes9x-rr (qusb2snes)

<p>Le Tracker Automatique ne fonctionne qu'avec Snes9x-rr à partir de la version 1.54.

<p>Voici où trouver les versions compatibles :

* Vous pouvez trouver Snes9x-rr version 1.54 dans le dossier "C:\Program Files (x86)\EmoTracker\Connectors\snes9x"
* Vous pouvez trouver les versions les plus récentes sur la [Page GitHub de Gocha](https://github.com/gocha/snes9x-rr/releases).

<b><u>ATTENTION</u> : seule la version en 32bits de Snes9x-rr est compatible avec le Tracking Automatique !!!</b>

<p>Vous pouvez télécharger QUsb2Snes sur le GitHub de Skarsnik : [Releases . Skarsnik/QUsb2snes](https://github.com/Skarsnik/QUsb2snes/releases)

<ol>
<li>Démarrer QUsb2Snes, clic-droit sur l'icône dans la barre de notification et choisir "Périphériques > Enable LUA bridge (Snes9x-rr/BizHawk)"</li>
<img src=https://www.dropbox.com/s/cd48zdovuy7i0u4/ItemsAutotracker_Snes9x-rr_qusb2snes1.png?raw=1></img>
<li>Lancer Snes9x-rr, et lancer le jeu randomisé.</li>
<li>Démarrer le script LUA fourni par QUsb2Snes (vous devrez aller dans le dossier où vous avez décompressé QUsb2Snes)</li>
<img src=https://www.dropbox.com/s/kav8n44iz3yy07f/ItemsAutotracker_Snes9x-rr_Lua1.png?raw=1></img>
<img src=https://www.dropbox.com/s/ml4srqacsrk8cei/ItemsAutotracker_Snes9x-rr_qusb2snes2.png?raw=1></img>
<li>Démarrer EmoTracker et faire un clic-droit sur l'icone de robot et choisir "SNES > SD2SNES" (l'icone de robot d'EmoTracker passera au bleu)</li>
<img src=https://www.dropbox.com/s/082aqarqnyz4b3g/ItemsAutotracker_EmoTrackerStartSD2SNES.png?raw=1></img>
<li>Le Tracker Automatique d'Items est prêt</li>
</ol>

## BizHawk - LUA

<p>Vous pouvez trouver BizHawk sur le GitHub du projet BizHawk : [Releases . TASVideos/BizHawk](https://github.com/TASVideos/BizHawk/releases)

<b><u>ATTENTION</u> : Pour que le LUA fonctionne, vous devrez obligatoirement utiliser
<ol>
<li>Une version de Bizhawk compatible avec le Crowd Control (2.3.0, 2.3.1, et 2.4.2) !</li>
<li>Un coeur BSNES (Mercury balanced ou accuracy sont recommandés) !</li>
</ol>
</b>

<ol>
<li>Démarrer EmoTracker sur le Tracker d'Items</li>
<li>Activer le LUA dans EmoTracker en faisant un clic-droit sur l'icone de robot (l'icone deviendra jaune)</li>
<img src=https://www.dropbox.com/s/mz1r0aliyjhnhwy/ItemsAutotracker_EmoTrackerStartLua.png?raw=1></img>
<li>Démarrer l'émulateur BizHawk, configurer le Core BSNES</li>
<img src=https://www.dropbox.com/s/x0lzilhpcfijbs1/ItemsAutotracker_BizHawk_Lua1.png?raw=1></img>
<li>Aller dans "Config", puis "Customize". Dans l'onglet "advanced", sélectionner "Lua+LuaInterface" et redémarrer Bizhawk pour appliquer la modification</li>
<img src=https://www.dropbox.com/s/l1lopm5kwlzrmcw/ItemsAutotracker_BizHawk_LuaConfig.png?raw=1></img>
<li>Lancer la seed</li>
<li>Démarrer le script LUA pour la connexion avec EmoTracker (l'icone de robot d'EmoTracker passera au bleu)</li>
<img src=https://www.dropbox.com/s/as0g9ng6fr6f41e/ItemsAutotracker_BizHawk_Lua2.png?raw=1></img>
<img src=https://www.dropbox.com/s/4yz3o4wp0q2r8iy/ItemsAutotracker_BizHawk_Lua3.png?raw=1></img>
<img src=https://www.dropbox.com/s/j59wfwmhlfqbfaw/ItemsAutotracker_BizHawk_Lua4.png?raw=1></img>
<img src=https://www.dropbox.com/s/ssfn2z6g9chlcw4/ItemsAutotracker_BizHawk_Lua5.png?raw=1></img>
<li>Le Tracker Automatique d'Items est prêt</li>
</ol>

## BizHawk - QUsb2Snes

<p>Vous pouvez trouver BizHawk sur le GitHub du projet BizHawk : [Releases . TASVideos/BizHawk](https://github.com/TASVideos/BizHawk/releases)

<p>Vous pouvez télécharger QUsb2Snes sur le GitHub de Skarsnik : [Releases . Skarsnik/QUsb2snes](https://github.com/Skarsnik/QUsb2snes/releases)

<b><u>ATTENTION</u> : Pour que cela fonctionne vous devrez obligatoirement utiliser
<ol>
<li>Un coeur BSNES (Mercury balanced ou accuracy sont recommandés) !</li>
<li>La plupart des versions de BizHawk devraient fonctionner avec QUsb2Snes</li>
</ol>

<ol>
<li>Démarrer EmoTracker sur le Tracker d'Items</li>
<li>Démarrer QUsb2Snes, clic-droit sur l'icône dans la barre de notification et choisir "Périphériques > Enable LUA bridge (Snes9x-rr/BizHawk)"</li>
<img src=https://www.dropbox.com/s/cd48zdovuy7i0u4/ItemsAutotracker_Snes9x-rr_qusb2snes1.png?raw=1></img>
<li>Démarrer l'émulateur BizHawk, configurer le Core BSNES</li>
<img src=https://www.dropbox.com/s/x0lzilhpcfijbs1/ItemsAutotracker_BizHawk_Lua1.png?raw=1></img>
<li>Aller dans "Config", puis "Customize". Dans l'onglet "advanced", sélectionner "Lua+LuaInterface" et redémarrer Bizhawk pour appliquer la modification</li>
<img src=https://www.dropbox.com/s/l1lopm5kwlzrmcw/ItemsAutotracker_BizHawk_LuaConfig.png?raw=1></img>
<li>Lancer la seed</li>
<li>Démarrer le script LUA suivant pour la connexion de BizHawk avec QUsb2Snes</li>
<img src=https://www.dropbox.com/s/as0g9ng6fr6f41e/ItemsAutotracker_BizHawk_Lua2.png?raw=1></img>
<img src=https://www.dropbox.com/s/4yz3o4wp0q2r8iy/ItemsAutotracker_BizHawk_Lua3.png?raw=1></img>
<img src=https://www.dropbox.com/s/uor05qhd57qc0pl/ItemsAutotracker_BizHawk_Lua4-2.png?raw=1></img>
<img src=https://www.dropbox.com/s/ssfn2z6g9chlcw4/ItemsAutotracker_BizHawk_Lua5.png?raw=1></img>
<li>Démarrer EmoTracker et faire un clic-droit sur l'icone de robot et choisir "SNES > SD2SNES" (l'icone de robot d'EmoTracker passera au bleu)</li>
<img src=https://www.dropbox.com/s/082aqarqnyz4b3g/ItemsAutotracker_EmoTrackerStartSD2SNES.png?raw=1></img>
<li>Le Tracker Automatique d'Items est prêt</li>
</ol>

## RetroArch

<p>Vous pouvez télécharger RetroArch sur le site officiel : [RetroArch - Downloads](https://www.retroarch.com/?page=platforms)

<p>Vous pouvez télécharger QUsb2Snes sur le GitHub de Skarsnik : [Releases . Skarsnik/QUsb2snes](https://github.com/Skarsnik/QUsb2snes/releases)

<b><u>ATTENTION</u> : Pour que cela fonctionne vous devrez obligatoirement utiliser
<ol>
<li>Les coeurs SNes9x et BSNES (Mercury balanced ou accuracy sont recommandés) !</li>
<li>Il semble que la version 0.7.18 de QUsb2Snes ne fonctionne pas, n'hésitez donc pas à utiliser une version plus ancienne</li>
</ol>

<ol>
<li>Modifier le fichier "retroarch.cfg" et fixer la valeur suivante : <code>network_cmd_enable = "true"</code></li>
<img src=?raw=1></img>
<li>Démarrer QUsb2Snes, clic-droit sur l'icône dans la barre de notification et choisir "Périphériques > Enable RetroArch virtual device"</li>
<img src=?raw=1></img>
<li>Lancer RetroArch, charger le core Snes9x ou BSNES, et lancer le jeu randomisé.</li>
<img src=?raw=1></img>
<li>Démarrer EmoTracker et faire un clic-droit sur l'icone de robot et choisir "SNES > SD2SNES" (l'icone de robot d'EmoTracker passera au bleu)</li>
<img src=https://www.dropbox.com/s/082aqarqnyz4b3g/ItemsAutotracker_EmoTrackerStartSD2SNES.png?raw=1></img>
<li>Le Tracker Automatique d'Items est prêt</li>
</ol>

## SD2SNES

<p>Vous pouvez télécharger SD2SNes sur le site du projet : [Downloads - project sd2snes](https://sd2snes.de/blog/downloads)

<p>Vous pouvez télécharger USB2SNes sur le GitHub de RedGuyyyy : [Releases . RedGuyyyy/sd2snes](https://github.com/RedGuyyyy/sd2snes/releases)

<p>Vous pouvez télécharger QUsb2Snes sur le GitHub de Skarsnik : [Releases . Skarsnik/QUsb2snes](https://github.com/Skarsnik/QUsb2snes/releases)

<p>Sur votre carte SD, suivez les étapes suivantes :
<ol>
<li>Sauvegardez vos jeux (dossier "saves") et le dossier SD2SNES entier quelque part sur votre PC, puis, supprimez le dossier SD2SNES de votre carte SD</li>
<li>Téléchargez et décompressez le programme SD2SNES sur votre carte SD</li>
<li>Remettez votre sauvegarde du dossier "saves" sur la carte SD</li>
<li>Connectez votre SD2SNES via un câble micro-USB et lancez SD2SNes</li>
<li>Téléchargez et décompressez usb2snes ou QUsb2Snes</li>
<li>Lancez le programme "usb2snes.exe" ou "QUsb2Snes" (selon ce que vous avez choisi d'utiliser)</li>
<img src=https://www.dropbox.com/s/mrr740aotdg8ewn/ItemsAutotracker_SD2SNES_usb2snes.png?raw=1></img>
<img src=https://www.dropbox.com/s/ck5f1mwm7tr053o/ItemsAutotracker_SD2SNES_qusb2snes.png?raw=1></img>
<li>Une icone devrait apparaitre à droite de la barre des tâches</li>
<img src=https://www.dropbox.com/s/w99mvj3bvucxb82/ItemsAutotracker_SD2SNES_icone.png?raw=1></img>
<li>Lancez EmoTracker</li>
<li>Cliquez le robot en bas à droite dans votre fenêtre EmoTracker, et sélectionnez SD2SNES : le robot devrait passer au bleu</li>
<img src=https://www.dropbox.com/s/082aqarqnyz4b3g/ItemsAutotracker_EmoTrackerStartSD2SNES.png?raw=1></img>
<li>Le Tracker Automatique d'Items est prêt</li>
</ol>

## SNES Mini

<p>Vous pouvez télécharger QUsb2Snes sur le GitHub de Skarsnik : [Releases . Skarsnik/QUsb2snes](https://github.com/Skarsnik/QUsb2snes/releases)

<p>Voici la version recommandée de QUsb2Snes à utiliser (n'hésitez pas à tester les versions les plus récentes) : [Release v0.7.8 . Skarsnik/QUsb2snes](https://github.com/Skarsnik/QUsb2snes/releases/tag/v0.7.8)

<p>Vous pouvez télécharger Hakchi2 CE sur le GitHub de la Team Shinkansen : [Releases . TeamShinkansen/hakchi2](https://github.com/TeamShinkansen/hakchi2/releases)

<ol>
<li>Téléchargez qSD2SNES, qui émule votre SNES mini comme SD2SNES</li>
<li>Téléchargez la dernière version de Hakchi2 CE</li>
<li>Dans le dossier qUSB2SNES, prenez le fichier serverstuff.hmod et déposez le dans Hakchi2 CE</li>
<li>Ouvrez qSD2SNES. L'application sera réduite dans la barre des tâches.</li>
<li>Faites un clic droit sur l'application, allez dans Appareils et sélectionnez "enable SNES Classic support (experimental)"</li>
<li>Cliquez le robot en bas à droite dans votre fenêtre EmoTracker, et sélectionnez SD2SNES : le robot devrait passer au bleu</li>
<img src=https://www.dropbox.com/s/082aqarqnyz4b3g/ItemsAutotracker_EmoTrackerStartSD2SNES.png?raw=1></img>
<li>Le Tracker Automatique d'Items est prêt</li>
</ol>

# Testez

<p>Si vous avez la moindre question, n'hésitez pas à la poser sur les discords d'EmoTracker (canal #pack-support) ou d'Illusion of Gaia Randomizer (canal #tracker).