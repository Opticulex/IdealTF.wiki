The bot is comprised of four parts. The Launcher, Trade Bot and subsystem.

## The Launcher

The launcher does everything through a GUI, making adding itemconfigs, changing details, modes and settings easier. The launcher also calls some executables to perform tasks such as compiling settings and running updates. For the most past, everything that makes the bot tick and work is inside the TradeBot.bat file.

## The bot

Once you launch the bot, it verifies some data such as installs and program versions and sets a few version/build variables. It then resets a lot of config values for your inputted SteamID, Steam Name and screen size, as well as options such as accept/decline all, donation mode and all those settings. It then compiles the settings (if not already done), reads those settings and calls them into the program, updating the bots preferences. Once it has verified the program is running with the correct settings, it downloads a screen size config with coordinates of many items (trade button locations, item locations etc) based on your screen size. 

Once done it has completed the setup and will begin its first cycle. It sets a random tradeid for the cycle and re-checks the bots current status (to see if the user has exited the launcher or stopped the bot). It then creates some temporary files which are used to check for trade holds and incoming trade offers (all done automatically and data is based on preferences). It then switches windows over to the trade offer page in Chrome (Firefox and IE/Edge support under development) and refreshes the page. It then launchers the trade checker to see if any offers are incoming or pending.

If it finds no offers, it ends the current cycle and starts a new one. If it detects an offer it opens the offer up, waits for it to load and maximises the offer trade window (for consistency). It then goes into ItemCheck mode and goes through the itemcheck entries and works through them.

The itemcheck system loops and creates several files for each trade offer item spot and if it detects an offer in any one of those spots it adds the value of the item to the overall value (of the bot or users side). Once it has complete this for both the bot and user it returns to the itemcheck list and does the above steps for the next item.

Once there are no more items left to check it finish the itemchecker and starts the itemprice method. The itemprice method compares both prices, for the bot and user, and if they meet the criteria (user > bot, user = bot there is a margin of error put in place so that scrap and reclaimed can add up as they do not round into an even number) it accepts the trade and finishes the cycle. I the trade has invalid items (or at least the bot thinks so), it declines the offer and finishes the cycle.

A cycle takes 10 seconds to detect a trade/finish the cycle if no item was found. Itemchecking takes about 1 second per item (if your hard drive has a slow write speed this may be longer, an SSD, even if small, is recommended for peak performance). A full trade can be completed in as little as 20 seconds. The error rate has been calculated at one error (minor, only affects that cycle) per 17000 cycles (about 2 days) and one fatal error per 300000-800000 cycles (about a month or so) (this data is based if the bot is set up completely correctly and no other external programs malfunction). The bot tries its hardest to recover from errors to minimise downtime.

## The subsystem

Most of what the bot does, be the GUI, the TradeBot.bat log or even the log file is not documented. 50% of actions are done completely hidden to the user as to make it easier to see when a problem does occur. The only visible actions are ones that show the overall task the bot is currently doing.

Unlike a visual error, subsystem errors may not be evident as they often run as error-suppressing executables that write all their files as temps that last for a few seconds. You should never encounter a subsystem error unless a file or directory decides to disappear or gets deleted (or your drive is at a high load and the subsystems write/reads get caught up in the queue for a while).

## Notes

This is not meant to be a developers guide to what every line of code does, just an overview of how it actually runs.