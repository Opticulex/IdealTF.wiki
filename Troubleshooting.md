# Troubleshooting errors

You may encounter errors or (hopefully not) bugs and glitches with the bot. Even though every effort has been done to patch and remove bugs, obviously some will remain. Below is a list of types of errors/bugs and how to deal with them.

**Tip!** Use CTRL+F to search for the error you are experiencing.

## Startup bugs

These are bugs that occur on program startup or login.

**Could not connect to server or internet**

This is usually an error with your computer. Just restart the program as startup can sometimes be slow. If the error persists and does not go away, verify that the trade bot has permission to download files from the internet (not blocked by antivirus or firewall) and you have a valid connection. Also, check that [Neocities](http://status.neocitiesops.net/) is up.

**Updates failed to install**

This is a local error, it is not caused by the bot or servers. It's usually caused if your hard drive is slowed down by high disk usage.

**Server is down for maintenance**

There is scheduled maintenance under way. If you see this error then we're probably fixing the server right at that moment! Wait a few minutes and try again. Scheduled maintenance is on Fridays and Sundays.

**Could not connect to login server**

This can often be caused by antivirus or firewall issues or if you click 'Start' too soon after the bot starts. Also, restart the bot and wait for it to load, then, in the top menu bar, go to `Run > Run Updates` and let it redo updates, then launch the bot. This is needed as on some slower or older systems, the bot skips updates for some bizarre reason, forcing you to do them manually. If the error persists try manually deleting `C:\OpticTradeBot\config\serverip.txt` or removing any duplicate IP entries. Also, make sure `C:\OpticTradeBot\config\botfiles\other\temp` exists. This error could just be the servers are actually down without notice.

**Incorrect username or password**

Check your username or password carefully and try again. Make sure you have the latest version of the bot as older ones may not have correct login protocols. If you have forgot your password, request it to be reset by contacting us.

## TradeBot bugs

These are bugs that happen when the bot is actually running.

**Please start the launcher** (err_launcher001)

The launcher was detected as not being started. Make sure it is open when the bot is running.

**Please launch the program from the launcher "Start" button** (err_launcher002)

You must log in before launching the bot.

**Config does not exist. Please log into the bot if you haven't already** (err_config001)

Config files were not made, this can be caused by closing the Launcher down and reopening it while in use. This error is highly undocumented.

**Screen Size Config is corrupt** (err_config002)

You entered an invalid screen size. Make sure it is in the `XXXXxYYYY` format and remove any spaces.

**Screen Size Config doesn't match current screen size** (err_config003)

*Depreciated function, will be removed in later version or release*

**Trade Hold present. Fatal error** (err_hold001)

The bot detected that you have an ongoing trade that is being held, please wait for that to complete or cancel it before using the bot.

**Config for [itemid] is invalid or does not exist** (ic_invalidcfg)

The bot is attempting to check an item that does not have a config. Item configs are located at `C:\OpticTradeBot\config\itemconfig`. Config files are stored with the name `[itemid].bat`.

**Config image for [itemid] is invalid or does not exist** (ic_invalidimage)

The bot cannot find the image for the item it is checking. Images are in 24-bit BMP format (.bmp) and stored in `C:\OpticTradeBot\config\itemconfig\img_[Screen resolution]\` with the name `[itemid].bmp`.

**Slot9 is NOT valid. Exiting call**

This is a *normal* error message that happens at the end of an item check for a specific item.

**Holdcheck timed out after [number] tries. (timed out)**

This is a *normal* error message that happens if a trade hold is not found. Ignore this message.

**Trade offer timed out after [number] tries. (timed out)**

This is a *normal* error message that happens if a trade offer was not found.

