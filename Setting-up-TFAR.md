# WIP
Working on this right now. If it's not finished when you read this, follow the [ACRE guide](https://github.com/a3g/a3g-information/wiki/ACRE-Guide), it works almost the same.
# Setting up TFAR
**Please follow every step of this guide. It is very important that you read everything carefully and follow every step.**  
If you don't, chances are high that you won't be able to communicate with anyone during ops or that you will miss some orders.
***
## Installation
### 1. Make sure you have the modpack installed and you are synched
This is indicated by a green tick in Btsynch next to the Arma 3 folder. If you don't see that tick, you are not synched.

### 2. Install Teamspeak version 3.0.12
As of 2015-01-06 we still use an old version of Teamspeak since we just switched to TFAR and it is still in a testing phase. Up/downgrade if you have a different version.
You can download the setup file here:
```
http://www.filehippo.com/download_teamspeak_client_64/15906/  (x64)
http://www.filehippo.com/download_teamspeak_client_32/15905/  (x86)
```
Make sure ArmA and Teamspeak are installed on the same harddrive. You're not required to install Overwolf. Your call.

**Do NOT use a different version of Teamspeak and do NOT update, or TFAR might no more work!**

### 3. Install the TFAR Teamspeak plugin
Open up your Arma 3 folder (usually found in `C:\Program Files\Steam\SteamApps\common\Arma 3`). Btsynch will have downloaded the mod folders into this directory and one of these contains the plugin.

Open `@a3gMP\teamspeak`. In this folder you will find some DLL files and 3 radio sound folders. Copy the appropriate DLL (so the 32bit one if you use 32bit Teamspeak, same thing for 64bit) and the `radio-sounds` folder in your Teamspeak plugin folder which can usually find under `C:\Program Files\TeamSpeak 3 Client\plugins`.  
If you dislike the radio sounds, you can overwrite the contents of the `radio-sounds` folder with the ones from `radio-sounds-old`.

### 4. Setting up Teamspeak
1. Go to Settings -> Setup Wizard, it will guide through the basic Teamspeak setup. Make sure to use push-to-talk (PTT) instead of voice activation.  
I would recommend using a button that is always in your reach for PTT, so for example a thumb button if your mouse has one, or Tab or Space. Make sure that they don't interefere with any of Arma's hotkeys. You do not need to set any hotkeys apart from PTT.

2. Go to Settings -> Options -> Hotkeys and select "Direct input" in the bottom right.

3. Enable the TFAR plugin by going to Settings -> Plugins and ticking "Task Force Arma 3 Radio". Make sure you have the Acre plugin disabled if you have used that before.

4. Go to Bookmarks -> Add Bookmark and put in the following:  
Label: a3g  
Address: 46.165.239.231  
Nickname: Your ingame name  
Server Password: 123456  
If you want, you can also disable the Teamspeak sound by selecting "Sounds deactivated" as sound pack in the bottom right.

5. Teamspeak must always run in Administrator mode or else your PTT key won't work. Right click on the ts3client_win**.exe in your Teamspeak directory and tick "Run this program as administator" in the compatibility tab.

### 5. Setting up Arma
1. Make sure Arma always runs in Administrator mode. Right click on the arma3.exe in your Arma 3 directory and tick "Run this program as administator" in the compatibility tab.

2. Unbind the following keybindings in your Arma 3 controls:  
Voice over network: 2x Caps Lock  
Push to talk: Caps Lock

### Done!

***
## Usage
### 1. Talking directly to somebody
To talk directly to somebody that is near you, you only have to press your PTT key. You can also change how far away somebody can hear you by pressing `Ctrl+Tab`, it will show your current talking mode in the bottom right of your screen.