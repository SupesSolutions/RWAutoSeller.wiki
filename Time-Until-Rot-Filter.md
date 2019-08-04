Time Until Rot Filter Also known as the Perishable Filter, this filter checks for items that can rot and checks the amount of time for that to happen.

Ignore Temperature/Refrigeration:
By default the filter checks the time til rot at the items current temperature, but if items are frozen this time will registers as infinite.  Usually this is fine, but if you have frozen items, they could be 4 days to 1 hour away from rotting, and if you suffer a solar flare, then those items will quickly cease to exist.  So if the Ignore Temperature/Refrigeration option is set, the current temperature is ignored and a new temperature of 18C degrees is used instead, this allows the checking of frozen items.

Days/Hours
This is the time to check, if items report they will rot in less time than this, the filter reports a hit.  note that if you put hours above 24, this is corrected after the filter updates, with values converted and combined with days with the appropriate remainder put into hours (e.g. 1 day and 25 hours will be converted to 2 days and 1 hour).