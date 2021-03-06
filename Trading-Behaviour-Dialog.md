Trading Behaviour options are map specific, and modify everything on how counts are done, how things are selected during trading and who does the trading.

<img src="images/BehaviourDialog.png" height="285" width="500"/>

<a id="ISSB"></a>**Improved Stackable Sell Behaviour**
If this is off, each row as it appears in the trade dialog is treated separately.  But when it is on however, matching rows are all put into one big pool and the count is used on the pool rather than just the individual rows.  This option is a legacy setting, and was made available for troubleshooting, but the code this option runs has been tested for years so it is extremely unlikely to ever need turning off, so should always be left on.

<a id="AI"></a>**AI Trading**
Turning on this option will allow colonists to go to the Comm's console or Passing Caravan automatically (it is not always instant), and has a lower priority than some other related work jobs) usually it will be your best negotiator, but whoever your negotiator, they will need to be set as a warden for AI Trading to work.  Multiple negotiators can be selected via the list of names on the right side, they are marked with 'W' if they have the Warden worktype selected, and 'P' for the preferred negotiator, the preferred negotiator will always be selected even if unchecked.

<a id="APT"></a>**Allow Partial Trading**
So neither yourself nor Traders have infinite money, so you cant always buy or sell everything.  If this option is off if the full amount cannot be selected, often due to a lack of silver, all affected rows are reset to the original amount.  When on, and the full amount cannot be selected, as much as possible will be selected without either your colony or trader's silver going into the red.  This setting has a good synergy with Repetition.

<a id="IUI"></a>**Include Unavailable Items**
Normally what is covered by orbital trade beacons is what is available to trade ships, and these items are used for the sell counts.  But if you wanted to check the count of all colony items, even if they are outside of the range of your beacons, then you can enable this.  This option works well with your Caravans you send out for trading (carrying a shopping list of course).

<a id="IEI"></a>**Include Equipped Items**
When this and 'Include Unavailable Items' are selected, pawns equipped apparel and equipped weapons are included in the count.  This does not include prisoners.

<a id="III"></a>**Include Inventory Items**
When this and 'Include Unavailable Items' are selected, pawns inventory items (often meals) are included in the count. 
 This does not include prisoners.

<a id="ASL"></a>**Alternate Shopping List Behaviour**
When unchecked, the default behaviour when a caravan carrying a shopping list is to use the rules that come from the originating colony map along with any other trade settings on that map.  But if checked, it wont use the colony map rules, but instead it will attempt to sell all items held by the caravan, food and pawns will remain unsold.  checked or unchecked, you are still require to have an active Trade Reports Printer in the originating colony.

<a id="REP"></a>**Repetition**
When trade items are run through the rules, this is usually done once.  Sometimes when the colony or the trader run out of silver, their silver sometimes goes back into the green because of another rule, Increasing Repetitions can help catch items that were skipped.  Works best on rule sets with a mix of sell and buy rules.