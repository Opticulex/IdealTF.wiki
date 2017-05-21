# How to set up the bot!

This guide will fully walk you through how to set up the bot.

If you have any difficulties or simply can't be asked to set it up (it's a lot of work) I can do it for you through TeamViewer. Just ask!

**[If you have any bugs or glitches visit the troubleshooting page](https://github.com/Opticulex/IdealTF/wiki/Troubleshooting)**

***
## Things you will need

All the things, such as hardware and software you will need to set up the bot.

### Hardware

You will need a separate device with a screen that has a resolution *at least* 1024x768. If your screen resolution is higher (such as 1920x1080), you can change it in your display settings. The bot is fully supported on 1366x768 so change the resolution to that if you can. Your device must have at least 2GB of RAM and a decent enough processor to load web pages fast. It is recommended you run the bot on Windows 10 so upgrade if you can.

### Software

Do a clean install of your OS to remove any software or files that will slow it down. You will need the latest version of the [Steam Desktop Authenticator](https://github.com/Jessecar96/SteamDesktopAuthenticator/releases), [Google Chrome](https://www.google.com/chrome/browser/desktop/index.html), [Steam](https://store.steampowered.com/about/), [AutoHotKey](https://autohotkey.com/download/) and Administrator access to the computer. It is recommended you have some firewall or antivirus installed (Avast is great).

## Installing

How to install the bot properly.

### Installation and quick setup

Download the latest release of the bot [here](https://github.com/Opticulex/IdealTF/releases). Extract the zip an move the `IdealTF` folder (inside `IdealTF-master`) to the `C:\` directory. Inside the `C:\IdealTF` directory should now be the folder `config`, `TradeBot.bat`, `IdealTF Control Panel.exe` and `Log.txt`. The Readme and License files can be deleted. This should have installed the bot fully!

### Starting up

The bot is always launched from `IdealTF Control Panel.exe`. Once you start it up it will take about 10 seconds to launch. It wil log you in automatically again if you have use the bot before. **Note: Do not hit 'Start' right away if it is your first use, follow the steps below**

## Setting up

How to set up the bot and get it up and running.

### Login

Click the 'Login' button an login with your provided details. **(This is NOT your Steam details)** If you don't have an account you can [create one here](https://IdealTF.neocities.org/signup.html). All details are encrypted. Once you login and the login window goes away without error you can press 'Connect' and it will connect you up. You will not need to login again ever until you press disconnect (so never, really)!

### Setting up data and settings

Navigate to the 'Settings' panel. Set the SteamID64 and display name of the bot. **This is not used to log in.** Set the resolution of the screen you are using. Now, click 'Save' to save your settings (just starting the bot before saving will not save and lose all your changes).

### Detecting trade offers

Go to your [trade offer page](https://steamcommunity.com/my/tradeoffers) (in Chrome maximised) and find the incoming offer button and crop it so you have something [like this](http://i.imgur.com/XH7kBpv.png). Save the image as a 24-bit BMP image in `C:\IdealTF\config\itemconfig\img_[Your Resolution]\itf_cfg_incoming.bmp`.

### Item Config

Now you have the bot set up it should be able to run but it will not see items in a trade! The item config can be a very advanced thing, especially if you aren't good at programming. I'll guide you through it!

Click the `Item Config` button on the settings page and a window should open up. You should see five entries listed (currency and incoming offers). These are protected and can not be modified directly. Don't delete or modify them unless you have a particular reason as they will reset when the bot is relaunched.

To add an item click 'Add' and enter the ID of the item. While it is strongly recommended you use TF2 Item ID's, you can use any name if you want (No spaces or special characters). Once you have entered the Item ID or name you can go on to enter the value of the item. The default system uses refined metal as a baseline (1 ref is equivalent to the value 100). You can use any other value such as Pounds, Dollars etc as long as it is an integer number (no decimals) and has no symbols (e.g. 69p would be 60, £1 would be 100). You can then set 'bot' and 'user'. Checking 'bot' makes the program check for the item in the bot's location (items you will lose in the trade) and 'user' makes it check for the item in the user location (items you will get in the trade). Selecting none of them will make the bot not search for the item. ('enabled' Serves no purpose at the moment)

Once you finish that a window will appear with some code you need to enter. Don't get scared! Simply use the button to copy the text to clipboard and open up `TradeBot.bat` in your preferred text editor. Scroll down to about line 300 or where you see the line `:: PLACE ALL ITEM CONFIGS BELOW THIS LINE (find_item_config)`. Paste the config below the lines.

You now need to add an image for the item so it can search for it. Send a bot the trade with the items you are adding in, open up the trade (in Chrome) and wait about 10 seconds, then maximise the window. PRT SC and paste into MSPaint or other photo editor and crop the image down to just the item. [These are some good examples](http://i.imgur.com/Le56P8p.png). Remember if the item has any qualities such as renamed, painted or etc, [this area on the item](http://i.imgur.com/2dCqem2.png) may have extra icons so your image should really only be of [this area](http://i.imgur.com/vAcDYEM.png).

Make sure you save the image as a 24-bit BMP image in `C:\IdealTF\config\itemconfig\img_[Your Resolution]\[Item ID].bmp`. And you're done!

If you want to remove the item from being checked, delete it from the Item Config page and remove its code from TradeBot.bat. Only add the item IDs of items you are actually trading currently. If you add many unnecessary entries you will drastically slow the bot down. If you want to temporarily disable an item from being checked (but not remove it), edit the item config file and set 'bot' and 'user' to false.

**Note:** As a safety precaution, add configs for all the items in your inventory (and don't add killstreaks or unusuals). If you have an item in the bot's inventory that doesn't have a config for it, it will *not* see it and may cause losses. Make sure you *properly* test out the bot's itemchecking by sending some test trades to make sure it works!

### Advanced config

The level of customisation from the actual User Interface is pretty limited, only showing the important features and tools. Go to `config\advancedconfig.bat` to change many advanced settings, all of which are labelled with instructions on how to use. Be careful, though, as it contains very powerful settings.

To edit the data of coordinates for your resolution, go to `config\[YOUR RESOLUTION]_[1,2,3]cfg.bat` to change the coordinates from there. This is good if your browser or screen has different scalings of stuff. '1cfg' are the coordinates for the bot's items and '2cfg' is for the user's items (lower one next to the Accept button of a trade). '3cfg' contains the general coordinates for stuff like buttons and icons.

If you want to add your own screen resolution to the bot you should copy an existing one and change the coordinates to that of your resolution. Use the Active Window Spy tool bundled with AutoHotkey and use the 'Absolute' coordinates.

### Extra features

In the UI you can enable accepting or declining all trade offers (regardless of their items or user). **BE REALLY CAREFUL WITH THIS, ANY and ALL offers with ANY items will be accepted/declined**. You can also set up the bot to only be active for a set period of time (e.g. from 21/05/17 11:10 to 23/05/17 14:10) if you want it to stop automatically while your are sleeping, for example. This is a Pro or higher feature and is not fully implemented yet.

Pro or higher users can also opt-in to Beta Mode, allowing them to try out or use experimental or incomplete features before they are added.

## Starting up

You made it far enough to start up the bot! Read below on how to actually control it when in use.

### Launch

Open a Chrome window on your trade offer page (maximised) and start the bot! To end the bot at any time simply close down the Command Prompt window. You can also press 'Stop' on the launcher to pause the bot to debug it. All actions should be logged to your Log.txt file so you can tell exactly when a trade was seen, accepted or declined and other actions.

## You're done!

Congrats! You now have your own fully functioning Steam trading bot! **+rep**

***

## Other Stuff

A list of other stuff to enhance user experience and productivity/deployment.

### Troubleshooter

The troubleshooter is an easy way to find out problems with your bot as it checks every file, directory and config for issues and probems. It is currently uner development and will be included as a scheduled beta in v2.5.0.

### Backup/Reset

The bot can often get corrupted or various files broken by update incompatibilities and network errors (it is in early development). These crashes can ofter result in the bot requiring a reinstall or major repairs. To stop you from losing all your preferences and settings (not your account though), see the 'Backup' and 'Restore' buttons to backup and restore your bot.

**Warning**

Backups and resets are perfectly safe but any changes done through them are irreversible. **DO NOT attempt to do a backup or reset while the bot is running, It will do a lot of bad stuff!**