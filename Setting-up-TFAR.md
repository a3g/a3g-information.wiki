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

***
## Usage
### 1. Talking directly to somebody
To talk directly to somebody that is near you, you only have to press your PTT key. You can also change how far away somebody can hear you by pressing `Ctrl+Tab`, it will show your current talking mode in the bottom right of your screen. For TvT games I would highly recommend to go on "Whisper" if you have radios.

### 2. Talking via the rifleman radios
Usually missions provide every player with a rifleman radio. They are meant to be used for important communications within your squad such as calling out enemies or calling for a medic; personal blogs do not belong on a radio channel. Please see [radio etiquette]() for proper procedures.

To transmit a message with your radio, press Caps Lock. An overlay in the bottom right of your screen will show up, telling you that you are currently transmitting, which radio you are transmitting with, what channel you are currently on and what frequency that channel is currently set to. Once you release Caps Lock it will say "Transmitted".

On mission start ask your squad leader what channel your squad is on. Most of the time Alpha will be on channel 1, Bravo on channel 2 and so on. To switch channels open your radio menu by pressing Ctrl+P. You can left and right click on the channel selector, when you switch channels it will tell you your current channel in the bottom right of the screen and on the radio programmer if you have one. Once you think you are on the right channel you can confirm this by quickly asking "Radio check?" via the radio and seeing if your squadleader responds.  
Additionally you can set the volume of your radio with the volume selector.

Rifleman radios have a maxium range of 2km. Be aware that hilly terrain can decrease this range significantly.

### 3. Talking via the personal radios (for squadleaders)
For basic functionality the personal radios work exactly the same as rifleman radios. However, they have some more features and can be used to contact command if you don't have a backpack radio since they have a maxium range of 5km.

One of these features is setting the radio to only play a channel on your left or right ear. This makes it easy to know if a message is sent via the command channel or the squad channel. I would highly recommend to set the command channel to the side which you can concentrate on better and your squad channel to the other one. Which side that is is personal preference. To switch which ear you can hear a channel on, press "Stereo settings" on your radio.

If you don't have a backpack radio, you can receive and transmit on two channels with a personal radio. For this you can set a default channel and additional channel. Switch to the channel you want as an additional channel, press "Set additional channel" and press "Stereo settings" to set it to one ear if so desired. Now switch back to your default channel (you can set your default channel to the other ear). You can transmit over your default channel by pressing Caps Lock as usual and you can transmit over your additional channel by pressing T.

The last feature is that you can turn on the speakers of your radio which will make people that are near you able to hear what you can hear. Simply press the "Speakers" button to enable and disable the speakers.

### 4. Talking via the long range/backpack radios (for squadleaders)
The backpack radios work exactly the same as the personal radios. The only differences are:
* maximum range is up to 20km
* press Ctrl+Caps Lock to transmit via the long range radios
* press Alt+P to configure your radio

### 5. Radio etiquette

### 6. Hotkeys