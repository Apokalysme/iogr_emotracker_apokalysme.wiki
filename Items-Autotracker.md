# Items Autotracker

## Summary

0. [Introduction to Items Autotracker](#introduction-to-items-autotracker)
1. [Snes9x-rr (LUA)](#snes9x-rr-LUA)
2. [Snes9x-rr (qusb2snes)](#snes9x-rr-qusb2snes)
3. [BizHawk - LUA](#bizhawk---lua)
4. [BizHawk - QUsb2Snes](#bizhawk---qusb2snes)
5. [RetroArch](#retroarch)
6. [SD2SNES](#sd2snes)
7. [SNES Mini](#snes-mini)

## Introduction to Items Autotracker

<p>Items Autotracker is only compatible with [Item Tracker](Item-Tracker).

<p>Here is all features currently supported by Items Autotracker :

* <u>Items acquisition and use :</u> each time you get and use an item (except for herbs)
* <u>Red Jewels given to Jeweler :</u> each time you use a Red Jewel or talk to Jeweler and choosing to give Red Jewels in your inventory
* <u>Needed Mystic Statues to finish seed :</u> when you talk to South Cape teacher
* <u>Mystic Statues acquisition :</u> each time you get a Mystic Statue
* <u>Hieroglyphs combination :</u> when you give Father's Journal to Pyramid Guide
* <u>Kara's paint location :</u> if you read Lance's Letter or you enter in the room where Kara's paint is located
* <u>Kara's rescue :</u> when you use Magic Dust on Kara's paint
* <u>Will and Freedan abilities :</u> each time you get an ability in Dark Space, and when you use the Light Jewel and the two Dark Jewels
* <u>Will's statistics :</u> each time you clean a room to get a stat orb or each time you use items that improve your statistics

<p> In following sections, you'll find all informations about how to setup Items Autotracker in most of cases.

## Snes9x-rr (LUA)

<p>Items Autotracker only works with version 1.54 and later of Snes9x-rr.

<p>Where can you find all compatible versions :

* You can find version 1.54 of Snes9x-rr in "C:\Program Files (x86)\EmoTracker\Connectors\snes9x"
* You can find all latest versions on the [Gocha's GitHub Page](https://github.com/gocha/snes9x-rr/releases).

<b><u>WARNING</u> : only 32 bits version of Snes9x-rr is compatible with Autotracking !!!</b>

<ol>
<li>Launch EmoTracker on Item Tracker mode</li>
<li>Enable and Start LUA in EmoTracker by right-clicking on robot icon (icon will become yellow)</li>
<img src=https://www.dropbox.com/s/mz1r0aliyjhnhwy/ItemsAutotracker_EmoTrackerStartLua.png?raw=1></img>
<li>Launch Snes9x-rr start your seed</li>
<li>Start LUA script to connect emulator and EmoTracker (EmoTracker robot icon should become blue)</li>
<img src=https://www.dropbox.com/s/kav8n44iz3yy07f/ItemsAutotracker_Snes9x-rr_Lua1.png?raw=1></img>
<img src=https://www.dropbox.com/s/d15o1z2vlsspcxm/ItemsAutotracker_Snes9x-rr_Lua2.png?raw=1></img>
<li>Items Autotracker is ready</li>
</ol>

## Snes9x-rr (qusb2snes)

<p>Items Autotracker only works with version 1.54 and later of Snes9x-rr.

<p>Where can you find all compatible versions :

* You can find version 1.54 of Snes9x-rr in "C:\Program Files (x86)\EmoTracker\Connectors\snes9x"
* You can find all latest versions on the [Gocha's GitHub Page](https://github.com/gocha/snes9x-rr/releases).

<b><u>WARNING</u> : only 32 bits version of Snes9x-rr is compatible with Autotracking !!!</b>

<p>You can download QUsb2Snes on Skarsnik's GitHub page : [Releases . Skarsnik/QUsb2snes](https://github.com/Skarsnik/QUsb2snes/releases)

<ol>
<li>Start QUsb2Snes, right-clic tray icon and choose "Devices > Enable LUA bridge (Snes9x-rr/BizHawk)"</li>
<img src=https://www.dropbox.com/s/cd48zdovuy7i0u4/ItemsAutotracker_Snes9x-rr_qusb2snes1.png?raw=1></img>
<li>Launch Snes9x-rr and run your seeded ROM</li>
<li>Start LUA script to connect emulator and QUsb2Snes (you need to go in directory where you unzipped QUsb2Snes)</li>
<img src=https://www.dropbox.com/s/kav8n44iz3yy07f/ItemsAutotracker_Snes9x-rr_Lua1.png?raw=1></img>
<img src=https://www.dropbox.com/s/ml4srqacsrk8cei/ItemsAutotracker_Snes9x-rr_qusb2snes2.png?raw=1></img>
<li>Start EmoTracker and right-clic autotracker and choose "SNES > SD2SNES" (EmoTracker robot icon should become blue)</li>
<img src=https://www.dropbox.com/s/082aqarqnyz4b3g/ItemsAutotracker_EmoTrackerStartSD2SNES.png?raw=1></img>
<li>Items Autotracker is ready</li>
</ol>

## BizHawk - LUA

<p>You can find BizHawk on BizHawk's GitHub project page : [Releases . TASVideos/BizHawk](https://github.com/TASVideos/BizHawk/releases)

<b><u>WARNING</u> : For LUA to work, you need to use
<ol>
<li>Bizhawk versions that are compatible with Crowd Control (2.3.0, 2.3.1, and 2.4.2) !</li>
<li>BSNES cores (Mercury balanced or accuracy are recommanded) !</li>
</ol>
</b>

<ol>
<li>Launch EmoTracker on Item Tracker mode</li>
<li>Enable and start LUA in EmoTracker by right-clicking on robot icon (icon will become yellow)</li>
<img src=https://www.dropbox.com/s/mz1r0aliyjhnhwy/ItemsAutotracker_EmoTrackerStartLua.png?raw=1></img>
<li>Launch BizHawk emulator, setup BSNES core</li>
<img src=https://www.dropbox.com/s/x0lzilhpcfijbs1/ItemsAutotracker_BizHawk_Lua1.png?raw=1></img>
<li>Go to "Config", then "Customize". In the advanced tab, select "Lua+LuaInterface" and then restart Bizhawk to apply the changes</li>
<img src=https://www.dropbox.com/s/l1lopm5kwlzrmcw/ItemsAutotracker_BizHawk_LuaConfig.png?raw=1></img>
<li>Run your seeded ROM</li>
<li>Start LUA script to connect BizHawk with EmoTracker (EmoTracker robot icon should become blue)</li>
<img src=https://www.dropbox.com/s/as0g9ng6fr6f41e/ItemsAutotracker_BizHawk_Lua2.png?raw=1></img>
<img src=https://www.dropbox.com/s/4yz3o4wp0q2r8iy/ItemsAutotracker_BizHawk_Lua3.png?raw=1></img>
<img src=https://www.dropbox.com/s/j59wfwmhlfqbfaw/ItemsAutotracker_BizHawk_Lua4.png?raw=1></img>
<img src=https://www.dropbox.com/s/ssfn2z6g9chlcw4/ItemsAutotracker_BizHawk_Lua5.png?raw=1></img>
<li>Items Autotracker is ready</li>
</ol>

## BizHawk - QUsb2Snes

<p>You can find BizHawk on BizHawk's GitHub project page : [Releases . TASVideos/BizHawk](https://github.com/TASVideos/BizHawk/releases)

<p>You can download QUsb2Snes on Skarsnik's GitHub page : [Releases . Skarsnik/QUsb2snes](https://github.com/Skarsnik/QUsb2snes/releases)

<b><u>WARNING</u> :
<ol>
<li>This works only with BSNES cores (Mercury balanced or accuracy are recommanded) !</li>
<li>Most versions of BizHawk should work here</li>
</ol>

<ol>
<li>Launch EmoTracker on Item Tracker mode</li>
<li>Start QUsb2Snes, right-clic tray icon and choose "Devices > Enable LUA bridge (Snes9x-rr/BizHawk)"</li>
<img src=https://www.dropbox.com/s/cd48zdovuy7i0u4/ItemsAutotracker_Snes9x-rr_qusb2snes1.png?raw=1></img>
<li>Launch BizHawk emulator, setup BSNES core</li>
<img src=https://www.dropbox.com/s/x0lzilhpcfijbs1/ItemsAutotracker_BizHawk_Lua1.png?raw=1></img>
<li>Go to "Config", then "Customize". In the advanced tab, select "Lua+LuaInterface" and then restart Bizhawk to apply the changes</li>
<img src=https://www.dropbox.com/s/l1lopm5kwlzrmcw/ItemsAutotracker_BizHawk_LuaConfig.png?raw=1></img>
<li>Run your seeded ROM</li>
<li>Start LUA script to connect BizHawk with QUsb2Snes</li>
<img src=https://www.dropbox.com/s/as0g9ng6fr6f41e/ItemsAutotracker_BizHawk_Lua2.png?raw=1></img>
<img src=https://www.dropbox.com/s/4yz3o4wp0q2r8iy/ItemsAutotracker_BizHawk_Lua3.png?raw=1></img>
<img src=https://www.dropbox.com/s/uor05qhd57qc0pl/ItemsAutotracker_BizHawk_Lua4-2.png?raw=1></img>
<img src=https://www.dropbox.com/s/ssfn2z6g9chlcw4/ItemsAutotracker_BizHawk_Lua5.png?raw=1></img>
<li>Start EmoTracker and right-clic autotracker and choose "SNES > SD2SNES" (EmoTracker robot icon should become blue)</li>
<img src=https://www.dropbox.com/s/082aqarqnyz4b3g/ItemsAutotracker_EmoTrackerStartSD2SNES.png?raw=1></img>
<li>Items Autotracker is ready</li>
</ol>

## RetroArch

<p>You can download RetroArch on RetroArch official website : [RetroArch - Downloads](https://www.retroarch.com/?page=platforms)

<p>You can download QUsb2Snes on Skarsnik's GitHub page : [Releases . Skarsnik/QUsb2snes](https://github.com/Skarsnik/QUsb2snes/releases)

<b><u>WARNING</u> : For this setup to work, you'll need to use
<ol>
<li>SNes9x core or BSNES cores (Mercury balanced or accuracy are recommended) !</li>
<li>It seems 0.7.18 version of QUsb2Snes doesn't work, feel free to test other versions</li>
</ol>

<ol>
<li>Edit "retroarch.cfg" file and set <code>network_cmd_enable = "true"</code></li>
<img src=?raw=1></img>
<li>Start QUsb2Snes, right-clic tray icon and choose "Devices > Enable RetroArch virtual device"</li>
<img src=?raw=1></img>
<li>Launch RetroArch, setup Snes9x or BSNES core, and run your seeded ROM</li>
<img src=?raw=1></img>
<li>Start EmoTracker and right-clic autotracker and choose "SNES > SD2SNES" (EmoTracker robot icon should become blue)</li>
<img src=https://www.dropbox.com/s/082aqarqnyz4b3g/ItemsAutotracker_EmoTrackerStartSD2SNES.png?raw=1></img>
<li>Items Autotracker is ready</li>
</ol>

## SD2SNES

<p>You can download SD2SNes on official website : [Downloads - project sd2snes](https://sd2snes.de/blog/downloads)

<p>You can download USB2SNes on RedGuyyyy's GitHub page : [Releases . RedGuyyyy/sd2snes](https://github.com/RedGuyyyy/sd2snes/releases)

<p>You can download QUsb2Snes on Skarsnik's GitHub page : [Releases . Skarsnik/QUsb2snes](https://github.com/Skarsnik/QUsb2snes/releases)

<p>On your SD card, follow these steps <b>(2 firsts steps are only needed if you need to update to new SD2SNES version)</b> :
<ol>
<li>Backup your games ("saves" folder) and your entire SD2SNES folder on your computer, and then, delete SD2SNES folder on your card</li>
<li>Download and unzip SD2SNES on you card</li>
<li>Put back your "saves" folder in place</li>
<li>Connect your SD2SNES with micro-USB connector and launch SD2SNES</li>
<li>Download and unzip usb2snes or QUsb2Snes</li>
<li>Launch "usb2snes.exe" or "QUsb2Snes" (depending on what you've chosen to use)</li>
<img src=https://www.dropbox.com/s/mrr740aotdg8ewn/ItemsAutotracker_SD2SNES_usb2snes.png?raw=1></img>
<img src=https://www.dropbox.com/s/ck5f1mwm7tr053o/ItemsAutotracker_SD2SNES_qusb2snes.png?raw=1></img>
<li>An icon should appear on your taskbar, to the right</li>
<img src=https://www.dropbox.com/s/w99mvj3bvucxb82/ItemsAutotracker_SD2SNES_icone.png?raw=1></img>
<li>Start EmoTracker and right-clic autotracker and choose "SNES > SD2SNES" (EmoTracker robot icon should become blue)</li>
<img src=https://www.dropbox.com/s/082aqarqnyz4b3g/ItemsAutotracker_EmoTrackerStartSD2SNES.png?raw=1></img>
<li>Items Autotracker is ready</li>
</ol>

## SNES Mini

<p>You can download QUsb2Snes on Skarsnik's GitHub page : [Releases . Skarsnik/QUsb2snes](https://github.com/Skarsnik/QUsb2snes/releases)

<p>Here is the recommended version of QUsb2Snes (feel free to test latest versions) : [Release v0.7.8 . Skarsnik/QUsb2snes](https://github.com/Skarsnik/QUsb2snes/releases/tag/v0.7.8)

<p>You can download Hakchi2 CE on Team Shinkansen GitHub page : [Releases . TeamShinkansen/hakchi2](https://github.com/TeamShinkansen/hakchi2/releases)

<ol>
<li>Download qSD2SNES, that emulate your SNES mini like SD2SNES</li>
<li>Download latest Hakchi2 CE version</li>
<li>In qUSB2SNES folder, take serverstuff.hmod file and put it in Hakchi2 CE</li>
<li>Launch qSD2SNES. Application will be reduced in taskbar.</li>
<li>Right-clic on qSD2SNES icon in taskbar, go to "Apparels" and select "enable SNES Classic support (experimental)"</li>
<li>Launch EmoTracker, right-clic on robot icon, and select SD2SNES : icon should become blue</li>
<img src=https://www.dropbox.com/s/082aqarqnyz4b3g/ItemsAutotracker_EmoTrackerStartSD2SNES.png?raw=1></img>
<li>Items autotracker is ready</li>
</ol>

# Test and Feedback

<p>If you have any questions, do not hesitate to ask it in the EmoTracker discord (#pack-support channel) or in the Illusion of Gaia Randomizer discord, (#tracker channel). 