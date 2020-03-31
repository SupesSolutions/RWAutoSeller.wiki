Every rule is made up of filters, these filters tell AutoSeller whether an item is or is not effected by the current rule, and passes this list of matched items down the line to be further processed (as defined by the rule itself)

When describing filters, I may mention if it misses, this is just another way of saying when it returns false.

There are many filters available (listed below), but the most common used filter is the Category filter if you are just starting out.

<ul>
      <li>[[Age Filter|Age Filter]]</li>
      <li>[[Animal Filter|Animal Filter]]</li>
      <li>[[Apparel Filter|Apparel Filter]]</li>
      <li>[[Bonded Filter|Bonded Filter]]</li>
      <li>[[Carrying Capacity Filter|Carrying Capacity Filter]]</li>
      <li>[[Category Filter|Category Filter]]</li>
      <li>[[Gender Filter|Gender Filter]]</li>
      <li>[[Health/Hitpoints Filter|Health Filter]]</li>
      <li>[[Low Stockpile Filter|Low Stockpile Filter]]</li>
      <li>[[Named Filter|Named Filter]]</li>
      <li>[[Quality Filter|Quality Filter]]</li>
      <li>[[Race Filter|Race Filter]]</li>
      <li>[[Currently Ill Filter|Sick Filter]]</li>
      <li>[[Skill Filter|Skill Filter]]</li>
	  <li>[[Smeltable/Can Smelt Filter|Smelt Filter]]</li>
      <li>[[Statistics Filter|Statistics Filter]]</li>
	  <li>[[Serum Filter|Serum Filter]]</li>
      <li>[[Made of Material Filter|Stuff Filter]]</li>
      <li>[[Time Filter|Time Filter]]</li>
      <li>[[Time Until Rot Filter|Time Until Rot Filter]]</li>
      <li>[[Trait Filter|Trait Filter]]</li>
      <li>[[Buy Price Filter|Value Filter]]</li>
      <li>[[Work Capable Filter|WorkTag Filter]]</li>
    </ul>

The AutoSeller framework also allows for external/custom filters to be added, all filters external or otherwise use the RWASFilterLib.IBaseFilter interface.  this allows for Mod Specific filters to be added, such as the Mod Specific Infused Filter.