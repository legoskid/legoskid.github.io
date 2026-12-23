---
layout: postcompact
title: Guide for MeowNet on the PS4
description: ‎
summary: Downgrade RR, get a plugin, make a token, and login!
---
Here is a guide for setting up MeowNet on the PS4.
#### Disclaimer
This is unofficial, MeowNet does not have an official PS4 build. We do some shenanigans here and I have abstracted that so bad people can't abuse it

## Video guide
<small>Illustrated by Claude. It's accurate tho</small>
<video controls playsinline preload="metadata" poster="/assets/meownet-ps4-guide.jpg" style="width: 100%; height: auto;"><source src="/assets/meownet-ps4-guide.mp4" type="video/mp4" /><a href="/assets/meownet-ps4-guide.mp4">Download the video guide</a></video>

## Step 0. Requirements
Difficulty: <span style="color: lime">Easy</span> (just need to follow instructions and retain information)

Time: 10-20 minutes, 16 steps in total
* You actually play MeowNet and not some other revival
* You should be logged into *a Steam account* linked to a MeowNet account.
* Jailbroken **PS4** is required<br/><small>I don't have a PS5 so I don't have an etaHEN plugin for it (if i'm wrong then go ahead)</small>
* US Rec Room is on the PS4.
* Your PS4 and computer are on the same network, therefore you have the same IP address. (Make sure you have VPNs, proxies, etc turned off)

#### Need an FPKG (you don't have RR)?
Use before it expires: [Click here to download](https://gofile.io/d/3ztuiQWe)

## Step 1. Downgrade Rec Room
1. [Click to download the pkg for Rec Room v5.17](http://gs2.ww.prod.dl.playstation.net/gs2/ppkgo/prod/CUSA08481_00/464/f_3bce993f5e1491e3fc608d7882216a24379ce20012b8f2bd6769d691fae9df36/f/UP2662-CUSA08481_00-RECROOM000000001-A0517-V0100.pkg)
2. Make sure your FTP server is on, I assume you will be using FTP. If it's not, go to GoldHEN Settings > Server Settings > Enable FTP Server
3. Transfer the pkg to your PS4.
4. Go to your PS4 and go to GoldHEN Settings > Debug Settings > Package Installer and install the pkg.

## Step 2. Generate token
MeowNet doesn't have PS4 login, we have to make one.
#### Important
<big>You need to repeat this step every 10 hours, or whenever you want to play again.</big> Unfortunately, this token expires after that amount of time. However, this process is super quick. Info: "Regenerate your token" section below

This token is linked to your IP address.
1. [Click to download Radium.DataExporter.Client](/assets/publish.7z)<br/><small>*Unlike the name suggests, this is not the Radium Data Exporter.* It is a modified version that we are using!</small>
2. Extract the file somewhere.
3. If you do not have Rec Room in your Steam library, open `steam_appid.txt` and change the number to `480`. Otherwise, leave it as is.
4. Open Steam, if it isn't open already.
5. Open `Radium.DataExporter.Client.exe`
6. Select your account with your arrow keys and press enter.

## Step 3. Get the plugin
1. [Click to download the plugin (meowps4.prx)](/assets/meowps4.prx)
2. Transfer meowps4.prx into `/data/GoldHEN/plugins` on your PS4.
3. Add to `/data/GoldHEN/plugins.ini`:
```
[CUSA08481]
/data/GoldHEN/plugins/meowps4.prx
```
4. On the top of the page, press the button that says *"Download personalized config.ini"* (refresh the page if you don't see it)
5. Make a folder in `/data` on your PS4, and name it `meowps4`. Transfer the config.ini into that folder.

## Step 4. Verify it works!
1. Make sure the Plugin Loader is enabled. Go to GoldHEN Settings > Plugins Settings > Enable Plugins Loader to enable it.
2. Open Rec Room on your PS4.
3. If you get any "Added to \[Downloads\]" notifications, open your Notifications menu to delete the update.
4. Hopefully, you login!
* If you get a "You must update the application to start it" message, delete `/user/downloads/CUSA08481/` and try again.
* **If you get a "An error occurred" or "Unable to verify PlayStation Network" error, you have to regenerate your token, see the section below.**
* If you get a "Failed to connect to RecNet (error code: summer)" or "You are not signed into PlayStation™Network" error, make sure you got the plugin. *Also make sure Rec Room hasn't updated, if it did, follow Step 1 again to downgrade Rec Room.*

## Regenerate your token
**Regenerate your token, to fix the "An error occurred" error.**

This is quite simple.
1. Simply open `Radium.DataExporter.Client.exe` again.
2. Select your account once more.
3. Try to login on your PS4.

## Disadvantages
* You cannot join any Rec Room Studio rooms due to missing assetbundles. Unfortunately, since as of 12/19 the RecCenter is a RRS room, you can't go there. This also means you can't play Showdown, MakeItToMidnight, or MyLittleMonsters.
* HUGE lag spikes, sometimes.

## Talk here ⬇ (or maybe ask for help)
ios next???? But give me like 2 weeks oaml
