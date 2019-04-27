Chain Rules are a special type of rule that has other rules nested within them.

Chain Rules can use groups and filters just as any other rule can, and any nested rules will also be affected by the groups/filters in the chain

Library functions trigger on the deepest normal rule in the Chain (know as the 'End Rule'), what this means is that the properties set by the End Rule will be applied (with filters/groups augmented by the Chain Rule).

If the Chain Rule has no groups/filters but the End Rule does, a pass-through effect will happen and only the End Rule's Filters/Group will be used.  The same 'pass-through' effect can happen in the opposite way round.

If a rule type utilises multiple root groups (like Auto Caravan Equip does) the pass-through effect happens on a per root basis, one root can be blank and the other can have filters/groups, the pass-through will happen on the blank root, but the other root will still effect the results of the End Rule.