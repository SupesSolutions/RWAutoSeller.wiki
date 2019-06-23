Groups are containers that don't do much by themselves, but rather they control the logic between multiple filters or even between other groups.

If you create a rule with multiple groups, it is highly recommended to name each group to make your rules easier to maintain should you need to edit them later.  Naming your group can be done via the text box at the top right of the edit rule interface.

Every rule contains at least one Root Group, which can be switched between on the top of the edit rule interface.  At this time only the Auto Caravan Equip extension uses more than one Root Group.

A group can be toggled between AND logic or OR logic (shown as Venn Diagrams), by default they evaluate as AND.

<img src="images/AndVenn.png"/>

when using AND logic, all filters/groups must evaluate as true for the current group to evaluate as true.

<img src="images/OrVenn.png"/>

when using OR logic, at least one filters/group must evaluate as true for the current group to evaluate as true.

<img src="images/XorVenn.png"/>

when using XOR logic, at least one but not all filters/group must evaluate as true for the current group to evaluate as true.

You can invert the results of a group by right clicking and selecting Negate, this can be used for creating exceptions.

Groups can be set to inactive, which allows you to keep the group in the rule without having to delete the group.