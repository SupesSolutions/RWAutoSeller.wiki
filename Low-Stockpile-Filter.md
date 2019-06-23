The Low Stockpile Filter (aka Low Stack Filter) checks how many of an item you have.  this allows you to buy or sell only when you have low stock of an item (or if the group is negated, high stock of an item).

<img src="images/LowStock.png" height=400/>

It checks by type, so stats like quality and stuff type are ignored, and will all be part of the same count.  This is fine for the intended purpose of this filter, as it is intended to be used for things like food, medicine and other stacked items.

If you have Row Def selected (which it is by default) then the count of items of the same type as what is currently being checked will be evaluated against the 'Flag If Under' level that you have set.

If you have Specific Def selected, then you will need to search for the item type that you'd like to check for and select it, once selected, the searchlist will disappear.  The type of the current item is ignored and instead uses the selected defs count.

If Include Equipment and Inventories is selected, this includes pawns equipped weapons and inventory items in the count.  Note although this works in a similar way to the Trade Behaviour 'Include Equipped Items' and 'Include Inventory Items' options, filters are not bound by specific Rule Type options (any filter can be used with any type of rule, be that Trade Rule, Caravan Equip Rule or otherwise), so this option is provided separately.

Because this filter is more taxing than most other filters, it highly recommended to pair this filter with a category filter, and add the Low Stockpile Filter last so it only runs the filter when needed.

