Rules define what items are affected (through groups and filters) and how it affects items.

AutoSeller comes with the Trade rule type, which at it's most technical the list of tradeable items are run through the groups/filters, those that remain are counted, and then what is sold/bought is adjusted based on what has been set in rule properties.

Trade rule properties are:

#### Sell When Over
Autoseller will try to keep this number of items in your stockpile, but will sell any excess of items over that number.  If this is set to 0 and 'Buy When Below' is also set to 0, AutoSeller will sell all items that are returned by the Groups/Filters.

#### Buy When Below
If set, and if the number of items returned by the groups/filters is under this value, then AutoSeller will allow the rule to buy items.

#### Buy Upto Level
If AutoSeller has been allowed to buy items, AutoSeller will attempt to buy upto this number of items, so that you have this number of items in your stockpile after the trade is complete.

#### Treat Defs as Separate
if checked, each different type of item will have its own count and will act as if each type of item is in its own rule.  

e.g. if a rule returns hits on herbal medicine and glitterworld medicine, and you've set to buy upto 10, you will end up with 10 of each herbal medicine and 10 glitterworld medicine (ending up with 20 altogether).  if unchecked, the same rule will end up with 10 altogether (which might be something along the lines of 3 glitterworld and 7 herbal for example (3 + 7 = 10))

If Selling all, Treat Defs as Separate is ignored, and everything returned is just set to sell.

***

Trade rule behaviour for rules that overlap is overriding, in other words, if a two rules want to set the same item, whatever was set on an item by the former rule is ignored and the latter rule overrides it.

Should either Trader or Colony not have enough silver to set an item, the item will be skipped or partially set.  if you are finding you end up with silver to spare, then you can have AutoSeller Repeat applying trade rules multiple times by setting Repetitions from the Trading Behaviour Dialog, which is accessible from the Main Overview. 

