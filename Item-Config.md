## The Item Config

By now the bot should be able to run, but it can't detect any items in a trade! To fix this go to Settings > Item Config. You should see four entries, '5000', '5001', '5002' and '5021'.

These correspond to the official itemID's of TF2 Items. (5000=scrap, 5001=reclaimed, 5002=ref, 5021=key) The index can be found at `C:\OpticTradeBot\config\itemconfig\item_index.txt` locally or online [here](https://wiki.alliedmods.net/Team_fortress_2_item_definition_indexes).

## Adding items

### Setting up the config

Press Create and enter in the item id of the item you are adding. Press OK and enter the value of the item (1 ref=100, 1 rec=33, 1 scrap=11) and then press OK. The config entry will be automatically created Once you add an item through the config, a window will pop up telling you to paste some code into `TradeBot.bat`. This is crucial for setting up the items. Open up `C:\OpticTradeBot\TradeBot.bat` and CTRL+F and search for `find_item_config`. Paste the item config text below that line. 

### Adding the image

Send a trade via your main Steam Account (or ask a friend) with the items that you are adding in (on your bots computer, on chrome with a maximised window), PRT SC and paste into MSPaint or other photo editor and crop the image down to just the item (with the 1px orange border). Here's an example. Save the image as a 24-bit BMP image in `C:\OpticTradeBot\config\itemconfig\img_[Your Resolution]\[Item ID].bmp`. And you're done!

### Special features

If the item you have added will only be traded from your bot (e.g. a hat your selling), you can remove the `call :itemchecker_user` line. If the item is only going to be traded by users (e.g. currency going into the bot), you can remove `call :itemchecker_bot`. This will speed up the bot. If you want to remove the item from being checked, delete it fro the Item Config page and remove the code from TradeBot.bat.


## Notes:

Only add the item Ids of items you are actually trading. If you add many unnecessary entries you will drastically slow the bot down. If you want to temporarily disable an item from being checked, remove both `call :itemchecker_bot` and `call :itemchecker_user`. This will leave all the configs there, just not check the item.

The four item id's above (5000,5001,5002,5021) are automatically updated every few seconds and can not be edited.