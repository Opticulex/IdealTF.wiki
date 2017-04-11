# How to set up the bot!

This guide will fully walk you through how to set up the bot.

## Getting ready

**Hardware:**
You will need a spare computer with at *least* a 1024x768 or 1366x768 display (other resolutions can be set up but are not supported out-of-the-box) and 2GB of RAM able to function up to 24 hours a day. A spare laptop or old PC will do. It needs an internet connection and Windows 10 preferably (7 and 8 will work). If you have a higher display you can downsize it in your Display settings.

**Software:**
You will need a clean install of the latest version of [OpticTradeBot](https://github.com/Opticulex/OpticTradeBot/releases), [Steam Desktop Authenticator](https://github.com/Jessecar96/SteamDesktopAuthenticator/releases), [Google Chrome](https://www.google.com/chrome/browser/desktop/index.html), [Steam](https://store.steampowered.com/about/), [AutoHotKey](https://autohotkey.com/download/) and Administrator access to the computer.


## Pre-launch Setup

Once you have the computer up and running with all the programs installed, you will need to make a new Steam Account for the bot with a profile (or use one an old profile). It must not have a limited account and a Premium Team Fortress 2 account. Set up Steam Desktop Authenticator on the computer (you may have to wait for the trade hold to go). Install AutoHotKey.

Now you have all that set up, make Chrome maximised and on your incoming trade offers page and place your BlueStacks window in the top right corner on the Confirmations tab. The only places the bot will ever access are your incoming trade offers page, BlueStacks and the actual trade window.


## Launching for the first time

Download the .ZIP file and extract it. Copy the location `...\OpticTradeBot-master.zip\OpticTradeBot-master\OpticTradeBot` to the `C:\OpticTradeBot` directory so that `C:\OpticTradeBot` contains `TradeBotLauncher.exe`, `TradeBotLogin.exe`, `TradeBotBackground.exe`, `TradeBot.bat`, `Log.txt` and the folder `\config`. Start the Launcher. Create a firewall/antivirus exception for the launcher if required. You can now launch it! The bot usually takes 10 seconds to download and install updates and update the price database. The button 'Start' begins the bot (do not press until you have set up the bot), 'Stop' halts it and 'Reload' is used to reset temporary files and fix launcher issues. You can access more settings and options in the top menu bar.


## Setting the settings

Go to the Settings page (via the button or menu bar). Set the SteamID64 of the bot and the Bots Steam Name. DebugMode should be enabled by default (if not, enable it). The 'Skip Refresh', 'Skip Confirmation' and 'Skip Auth' settings should be unchecked unless you want to disable core functions of the bot for debugging purposes. 

'Auth Mode' makes the bot ONLY look and accept offers in mobile authenticator, you can use this with your main steam account to disable the need of having to mobile-auth your trade offers (back like in the old days)!

'Custom Config' and 'Item Config' must be checked or the bot can not check trade offer items.

The 'View Config' button takes you to the config directory at `C:\OpticTradeBot\config` of the bot, to see where all the bots config is. The 'View Logs' button opens the log file `C:\OpticTradeBot\Log.txt` of the bot's actions.

Once you have modified with any settings, make sure to hit 'Save' to save them. If you made a mistake or want to wipe everything, press 'Reset' (this does not wipe item config to avoid accidents).

### [Make the bot look for items (Item Config)](https://github.com/Opticulex/OpticTradeBot/wiki/Item-Config/)

## Starting the bot

Once you've set up (mostly) everything you can press 'Start' on the launcher. You will be prompted to login. Please enter the details you have received or sign up if you are new! Logins are required every time you start the bot and are not stored locally. Once you have logged in the bot will start up.

**Notes:**

The login should first ask you for a `username` then `password`. Logins take about 5 seconds. The admins, me (Opticulex) and Shynaio have access to all passwords and usernames so it is *recommended* to use a different password than you use for Steam or any other important account. If your account details are fraudulently changed or stolen you may request a new account (the old one will be removed).

## Troubleshooting