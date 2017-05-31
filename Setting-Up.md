# How to set up the bot!

This guide will fully walk you through how to set up the bot. Content is frequently changed/added and reviewed to make sure it is accurate and informational to the latest version.

**[If you have any bugs or glitches visit the troubleshooting page](https://github.com/Opticulex/IdealTF/wiki/Troubleshooting)**

***

## Things you will need

All the things, such as hardware and software you will need to set up the bot.

### Hardware

You will need a dedicated separate device (or possibly virtual machine) with a screen that has a resolution of at least 1024x768 or 1366x768. If your screen resolution is higher (such as 1920x1080), you can change it in your display settings. The bot is fully supported on 1366x768 so change the resolution to that if you can. The device must have decent specs, though nothing fancy, about a minimal of 2-3GB RAM and any processor in the past 7 years or so (As long as it can load web pages fast you're ok). 

The bot is fully supported and recommended to run on Windows 10 but also works on Windows 8/8.1 and Windows 7. The bot does **not** work on Vista or XP. Multi-monitor setups are not supported.

### Software

You will need the latest version of the [Steam Desktop Authenticator](https://github.com/Jessecar96/SteamDesktopAuthenticator/releases), [Google Chrome](https://www.google.com/chrome/browser/desktop/index.html) (recommended), [Steam](https://store.steampowered.com/about/), [AutoHotKey](https://autohotkey.com/download/) and Administrator access to the computer. It is recommended you have some firewall or antivirus installed ([Avast](https://www.avast.com/) is great).

For editing code files, it is recommended you use a good editor such as [Notepad++](https://notepad-plus-plus.org/) or [Sublime Text](https://www.sublimetext.com/) (both free), as certain editors such as Notepad may not see line breaks making all the code bugged and on one line.

***

## Installing

How to install the bot properly.

### Installation and quick setup

Download the latest release of the bot [here](https://github.com/Opticulex/IdealTF/releases). Extract the zip an move the `IdealTF` folder (inside `IdealTF-master`) to the `C:\` directory. Inside the `C:\IdealTF` directory should now be the folder `config`, `TradeBot.bat`, `IdealTF Control Panel.exe` and `Log.txt`. The Readme, License and `config.yaml` files can be deleted. This should have installed the bot fully!

To set up Steam Desktop Authenticator download and run the latest version and set up your account following all the provided instructions. **MAKE SURE you write down your passkey and recovery codes once they are given!** After you have mobile auto set up on the device, navigate to `File > Settings` and Check `Periodically check for new confirmations and show a popup when they arrive`, `Check all accounts for confirmations` and `Auto-confirm trades`. Also, set the interval for checking to 5 seconds. You should always run the Authenticator in the background.

**Note:** You will have a 15-day trade cooldown restriction on the bots account once you have set it up, thanks, Steam.

### Starting up

The bot is always launched from `IdealTF Control Panel.exe`. Once you start it up it will take about 5-10 seconds to launch (auto updates). All features will be disabled as you need to log in first.

*Note: Your antivirus or Windows Firewall/SmartScreen may stop the bot from launching as it detects it as suspicious. To bypass the SmartScreen block click `More Info` and select `Run anyway`. For the technical side of things, this warning comes up because the program is unrecognised as coming from a trusted source due to a missing security certificate. I'll probably figure out how to add a certificate sometime in the future. ([VirusTotal scan](https://www.virustotal.com/en/file/136029cea80785e1a2b19140fc7973f406ee9644bb818315d669de5a8a4ab04a/analysis/1496190437/))*

***

## Setting up

How to set up the bot and get it up and running.

### Setting up data and settings

Navigate to the 'Settings' panel in the control panel and set the SteamID64 and display name of the bot's steam account. Set the resolution of the screen you are using. Now, click 'Save' to save your settings (ALWAYS press 'Save' to modify your changes as they are not automatically saved).

### Detecting trade offers

Go to your [trade offer page](https://steamcommunity.com/my/tradeoffers) (in Chrome maximised) and find the incoming offer button and crop it so you have something [like this](http://i.imgur.com/XH7kBpv.png). Save the image as a 24-bit BMP image in `C:\IdealTF\config\itemconfig\img_[Your Resolution]\itf_cfg_incoming.bmp`.

### Item Config

Now you have the bot set up it should be able to run, but it will **not** see any items in a trade! The item config can be a very advanced thing but does get easy after you've done it a few times. Here is a guide through it!

Click the `Item Config` button on the settings page and a window should open up. You should see five entries listed (currency and incoming offers configurations). These are protected and can not be deleted directly. You can still modify them if you want.

To add an item click 'Add' and enter the ID of the item. While it is strongly recommended you use a nice and neat naming system (e.g tf_item_[itemname]_[special quality]) so that it's easy to navigate, you can use any name if you want (No spaces or special characters). Once you have entered the Item ID or name you can go on to enter the value of the item. The default system uses refined metal as a baseline (1 ref is equivalent to the value 100, 1 scrap = 11, 1 rec = 33). You can use any other value such as Pounds, Dollars etc as long as it is an integer number (no decimals) and has no symbols (e.g. 60p would be 60, £1 would be 100). Make sure you have the prices set correctly if you are using real-world currency! You can then set 'bot' and 'user'. Checking 'bot' makes the program check for the item in the bot's location (items you will lose in the trade) and 'user' makes it check for the item in the user location (items you will get in the trade). Selecting none of them will make the bot not search for the item and can be used to disable an item from being checked temporarily.

Once you finish that a window will appear with some code you need to enter. Don't get scared! Simply copy the text to clipboard and open up `TradeBot.bat` in your preferred text editor. Scroll down to about line 300 or where you see the line `:: PLACE ALL ITEM CONFIGS BELOW THIS LINE (find_item_config)`. Paste the config below the lines.

You now need to add an image for the item so it can search for it. Send a bot the trade with the items you are adding in, open up the trade (in Chrome) and wait about 10 seconds, then maximise the window. PRT SC and paste into MSPaint or other photo editor and crop the image down to just the item. [These are some good examples](http://i.imgur.com/Le56P8p.png). Remember if the item has any qualities such as renamed, painted or etc, [this area on the item](http://i.imgur.com/2dCqem2.png) may have extra icons so your image should really only be of [this area](http://i.imgur.com/vAcDYEM.png). *NOTE: Do not resize or compress the image in any way, the ImageSearch system has to be a perfect match and does not have ANY margin of error, tut tut.*

Make sure you save the image as a 24-bit BMP image in `C:\IdealTF\config\itemconfig\img_[Your Resolution]\[Item ID].bmp`. And you're done!

If you want to remove the item from being checked completely, delete it from the Item Config page and remove its code from TradeBot.bat. Only add the item IDs of items you are actually trading currently. If you add many unnecessary entries you will drastically slow the bot down. If you want to temporarily disable an item from being checked (but not remove it), edit the item config file and set 'bot' and 'user' to false.

**Note:** As a safety precaution, add configs for all the items in your inventory (and don't add any items to the bots inventory that is not configured, or anything valuable for that matter). If you have an item in the bot's inventory that doesn't have a config for it, it will *not* see it and may cause losses. Make sure you *properly* test out the bot's itemchecking by sending some test trades to make sure it works! **The bot is designed for LOW-VALUE items and not for higher tier ones such as Unusuals/Australiums. While the bot can handle them, as a general safety rule don't do it.**

### Advanced config

The level of customisation from the actual User Interface is pretty limited, only showing the important features and tools. Go to `config\advancedconfig.bat` to change many advanced settings, all of which are labelled with instructions on how to use. Be careful, though, as it contains very powerful settings.

To edit the data of coordinates for your resolution, go to `config\[YOUR RESOLUTION]_[1,2,3]cfg.bat` to change the coordinates from there. This is good if your browser or screen has different scalings of stuff. '1cfg' are the coordinates for the bot's items (top row of items, the ones the bot will lose) and '2cfg' is for the user's items (lower one next to the Accept button of a trade). '3cfg' contains the general coordinates for stuff like buttons and icons.

To get the coordinates you want to use the Active Window Spy tool bundled with AutoHotkey. Simply click on the window you want and go over to the image/button/asset you want and toggle WIN+A to freeze/unfreeze the coords. Use the 'Absolute' coordinates.

You can use the above tool to modify the coordinates of an existing resolution. If you want to add your own screen resolution to the bot you should copy an existing one and change the coordinates to that of your custom resolution (It does take a bit of time to get all of them. In the future all screen resolutions will come with its config, rather than just 2 resolutions, but it does take a lot of time to do that).

### Extra features

In the UI you can enable accepting or declining all trade offers (regardless of their items or user). This is great if you want to block all offers for maintenance. There is no real use to allow ALL offers to be accepted (unless you're raffling off your entire bots inventory or something) so it's recommended to go into your advanced config file and set 'allow_all' to 'false'. This will disable people from fucking around with your bot when your backs turned and doing serious damage. I should *probably* pre-set this to false, hmmm. **BE REALLY CAREFUL WITH THIS, ANY and ALL offers with ANY items will be accepted/declined.**.

You can also set up the bot to only be active for a set period of time (e.g. from 21/05/17 11:10 to 23/05/17 14:10) if you want it to stop automatically while you are sleeping, for example. *This is a Pro or higher feature and is not fully implemented yet.*

Pro or higher users can also opt-in to Beta Mode, allowing them to try out or use experimental or incomplete features before they are added.

***

## Starting up

You made it far enough to start up the bot! Read below on how to actually control it when in use.

### Launch

Open a Chrome window on your [trade offer page](https://steamcommunity.com/my/tradeoffers) (maximised) and start the bot! To end the bot at any time simply close down the Command Prompt window and press 'Stop' in the control panel. Just pressing stop will wait for the bot to end its current cycle and will idle itself until it is started again (may be a bit buggy so follow through with the direct Command Prompt close option instead). All actions should be logged to your Log.txt file so you can tell exactly when a trade was seen, accepted or declined and other actions (e.g. Figuring out when and where the bot crashed if it happens to do so).

## You're done!

Congrats! You now have your own fully functioning Steam trading bot! **+rep** Give yourself a pat on the back and relax 👍.

***

## Other Stuff

A list of other stuff to enhance user experience and productivity/deployment.

### Troubleshooter/Debugger

The troubleshooter/debugger is an easy way to find out problems with your bot as it checks every file, directory and config for issues and problems. It is currently under development and will be included as a scheduled beta in 2.1.5.

### Backup/Reset

The bot can often get corrupted or various files broken by update incompatibilities and network errors (it is in early development). These crashes can ofter result in the bot requiring a reinstall or major repairs. To stop you from losing all your preferences and settings (not your account though), see the 'Backup' and 'Restore' buttons to backup and restore your bot.

Backups are extremely useful if you want to set up multiple bots on different computers, you can even have 2 bots running on the same Steam account if you really wanted to. Simply back up your bot and navigate to `C:\ProgramData\ITFBackup` and copy that backup to a sperate computers `C:\IdealTF`, you should be up in seconds. Even the login key is stored so you don't have to log in again. (Don't directly copy the `C:\IdealTF` directory from 1 drive to the other)

**Warning:** Backup and reset changes are irreversible and will directly alter your `C:\IdealTF`!

### Login (outdated)

Get a newer version wothout logins and no restrictions!

Click the 'Login' button and login with your provided details. **(This is NOT your Steam details)** If you don't have an account you can [create one here](https://IdealTF.neocities.org/signup.html). All details and logins are securely encrypted. Once you login you can press 'Connect' and it will connect you up. You will not need to login again ever until you press disconnect (so never, really)!

**Note:** If you are getting login errors, please refer to the [troubleshooting](https://github.com/IdealTF/IdealTF/wiki/Troubleshooting) wiki page.


***

*This wiki was last updated on the 31-05-2017 and is currently accurate.*

*If you spot any errors or want to suggest something be added, don't hesitate to contact us.*