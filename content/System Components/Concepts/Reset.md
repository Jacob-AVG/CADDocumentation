---
type: CADSystemConcept
---

![[InitErr#Commands require Error Traps]]

![[InitErr#Usage]]

### Function
Reset does the following:
- Ends the undo mark that was started in [[InitErr]]
- Runs **ClearAVVariables**, which will be made obsolete by [[Everything as a Function]]
- Perform garbage collection. This is meant to cleanup any leaked variables, or hanging objects.
- Reset the error trap to the value in **\*TEMPERR\*** as set in [[InitErr]]
- Perform a hard reset on the progress stack
- Restore system variables
- exit silently