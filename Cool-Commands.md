There are a few js and jQ commands you can execute to automate various functions such as opening trade offers, accepting declining, countering etc into your site's dev console (F12/Inspect Element). This doesn't require IdealTf or is used by IdealTF but could later be used to make some nice automation.

## Incoming/Sent offer page

**ShowTradeOffer( 'tradeofferid' );** - Opens offer in new window

*tradeofferid* - Trade offer ID. Can be found in the websites HTML as a hyperlink or through the output of the Steam Web API GetTradeOffers call.

**javascript:ReportTradeScam( 'steamid', "acountname" );** - Reports user for a trade scam. Requires additional input for a scam description. Does not include any trade offer identification.

*steamid* - SteamID (64) of user you are reporting.

*accountname* - Display name of the user you are reporting. Unknown whether this has to be an accurate name.

## Trade offer page

**ToggleReady( true )** - Confirms trade contents. (May require additional acceptance from popups such as 'Give this item away' and 'You will only receive the items in this window' warnings)

**ToggleReady( false )** - Undoes 'Confirm trade contents'.

**StartCounterOffer()** - Starts a counter trade for the offer.

**DeclineTradeOffer()** - Declines trade offer. (Requires additional acceptance from the 'Are you sure' popup warning). Can be better achieved with the Web API DeclineTradeOffer call.

**ConfirmTradeOffer()** - Confirms the trade offer. No other acceptance is needed. Can be tied into the Web API (due to it missing offer acceptance features).

**DismissTradeOfferWindow()** - Closes down the trade offer window. Does not decline the trade offer.

**ShowMenu( 'appselect', GetOptionsDivForActiveUser(), 'left' );** - Open select game dropdown menu for selected user's inventory.

**javascript:TradePageSelectInventory( user, appid, 0 );** - Select game to chose items from. Does not need the dropdown menu open.

*user* - Which user's inventory to select. *UserYou* for your inventory and *UserThem* for your trade partner.

*appid* - The Steam app ID of the game (e.g. 440 for Team Fortress 2). user must own the game.
