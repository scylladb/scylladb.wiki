## Abstract
Hinted Handoff is a feature that allows replaying failed writes. The mutation and the destination replica are saved in a log and replayed later according to the feature configuration. 

## Hinted Handoff Configuration Parameters 
 * Enabled/Disabled: enabled or disables the Hinted Handoff feature completely.
 * Disabled DC: disable the feature for the given DCs.
 * Maximum Hint Window: don't hint if the destination Node has been down more than this value.