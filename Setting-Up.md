# How to set up the bot!

This guide will fully walk you through how to set up the bot.

If you have any difficulties or simply can't be asked to set it up (it's a lot of work) I can do it for you through TeamViewer. Just ask!

**[If you have any bugs or glitches visit the troubleshooting page](https://github.com/Opticulex/OpticTradeBot/wiki/Troubleshooting)**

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

Download the latest release of the bot [here](https://github.com/Opticulex/OpticTradeBot/releases). Extract the zip an move the `OpticTradeBot` folder (inside `OpticTradeBot-master`) to the `C:\` directory. Inside the `C:\OpticTradeBot` directory should now be the folder `config`, `TradeBot.bat`, `TradeBotLauncher.exe`, `TradeBotLogin.exe`, `TradeBotBackground.exe` and `Log.txt`. The Readme and License files can be deleted. This should have installed the bot fully!

### Starting up

The bot is always launched from `TradeBotLauncher.exe`. Once you start it up it will take about 10 seconds to install updates. Once the message `Trade bot loaded!` is displayed, all the options will become available and you can set up. Don't rush to do stuff as even once everything seems loaded, a few sub-processes or operations may be finishing off. **Note: Do not hit 'Start' right away if it is your first use, follow the steps below**

## Setting up

How to set up the bot and get it up and running.

### Setting up data and settings

Navigate to the 'Settings' page. Set the SteamID64 and display name of the bot. **This is not used to log in.** Set the resolution of the screen you are using and make sure 'Enable Debug', 'Custom Config' and 'Item Config' are enabled. Now, click 'Save' to save your settings (just pressing 'Close' before saving will lose all your changes).

The button 'View Config' shows all the config files (useful for advanced debugging and modding). 'View Logs' shows a log of all bot activity and actions.

### Detecting trade offers

Go to your [trade offer page](https://steamcommunity.com/my/tradeoffers) (in Chrome maximised) and find the incoming offer button and crop it so you have something [like this](http://i.imgur.com/XH7kBpv.png). Save the image as a 24-bit BMP image in `C:\OpticTradeBot\config\itemconfig\img_[Your Resolution]\[Item ID].bmp`.

### Item Config

Now you have the bot set up it should be able to run but it will not see items in a trade! The item config can be a very advanced thing, especially if you aren't good at programming. I'll guide you through it!

Click the `Item Config` button on the settings page and a window should open up. You should see four entries (5000, 5001, 5002, 5021) listed. Don't delete or modify them unless you have a particular reason as they will reset when the bot is relaunched.

To add an item click 'Create' and enter the ID of the item. While it is strongly recommended you use TF2 Item ID's, you can use any name if you want (No spaces or special characters). Once you have entered the Item ID or name you can go on to enter the value of the item. The default system uses refined metal as a baseline (1 ref is equivalent to the value 100). You can use any other value such as Pounds, Dollars etc as long as it is an integer number (no decimals).

Once you finish that a window will appear with some code you need to enter. Don't get scared! Simply use the button to copy the text to clipboard and open up `TradeBot.bat` in your preferred text editor. Scroll down to about line 200 or where you see the line `:: PLACE ALL ITEM CONFIGS BELOW THIS LINE (find_item_config)`. Paste the config below the line.

You now need to add an image for the item so it can search for it. Send a bot the trade with the items you are adding in, open up the trade (in Chrome) and wait about 10 seconds, then maximise the window. PRT SC and paste into MSPaint or other photo editor and crop the image down to just the item. [These are some good examples](http://i.imgur.com/Le56P8p.png). Remember if the item has any qualities such as renamed, painted or etc, [this area on the item](http://i.imgur.com/2dCqem2.png) may have extra icons so your image should really only be of [this area](http://i.imgur.com/vAcDYEM.png).

Make sure you save the image as a 24-bit BMP image in `C:\OpticTradeBot\config\itemconfig\img_[Your Resolution]\[Item ID].bmp`. And you're done!

If you want to remove the item from being checked, delete it from the Item Config page and remove its code from TradeBot.bat. Only add the item Ids of items you are actually trading. If you add many unnecessary entries you will drastically slow the bot down. If you want to temporarily disable an item from being checked (but not remove it), remove both `call :itemchecker_bot` and `call :itemchecker_user` from its code snippet in `TradeBot.bat`. This will leave all the configs there, just not check the item.


### Item config Special features

If the item you have added will only be traded from your bot (e.g. a hat your selling), you can remove the `call :itemchecker_user` line. If the item is only going to be traded by users (e.g. currency going into the bot), you can remove `call :itemchecker_bot`. This will speed up the bot.

## Starting up

You made it far enough to start up the bot!

### Login

Click the 'Start' button in the launcher and a window should pop up prompting you to login. Enter in the username and password that you were provided with when setting up. **This is not your Steam password** If you don't have an account you can [create one here](https://optictradebot.neocities.org/signup.html). All details are encrypted. Once you have logged in you will not need to enter your password again until you restart the launcher.

### Launch

A Chrome window should appear on your trade offer page and the bot should begin! To end the bot at any time simply close down the Comman Prompt window. You can also press 'Stop' on the launcher to pause the bot to debug it.

## You're done!

Congrats! You now have your own fully functioning Steam trading bot! **+rep**

***

# Other Stuff

A list of other stuff to enhance user experience and productivity/deployment.

## Troubleshooter

*// TODO: Under development*

## Backup/Reset

The bot can often get corrupted or various files broken by update incompatibilities and network errors (it is in early development). These crashes can ofter result in the bot requiring a reinstall or major repairs. To stop you from losing all your preferences and settings (not your account though), we've implemented a simple backup/restore feature. Simply go to `Settings > Backup/restore` in the tom menu of the launcher and select 'Backup'. Enter in the location of your backup file, which will be `C:\OpticTradeBot\config\botfiles\tools` by default and let it back up. To do reset follow the same instructions.

**Warning**

Backups and resets are perfectly safe but any changes done through them are irreversible. You *will* encounter startup warning on the launchers next launch due to a little completely safe bug I'm fixing. **DO NOT attempt to do a backup or reset while the bot is running, It will do a lot of bad stuff!**