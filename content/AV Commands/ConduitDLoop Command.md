---
type: AutoCADCommand
commandName: ConduitDLoop
blurb: Remove the filleted corners from conduits
aliases:
  - ConduitDLoop
tags:
  - AutoCADCommand
  - unreviewed
cmdAliases:
  - CDLOOP
categories:
  - Conduit
dwgtypes:
  - "[[AV-200 - Riser]]"
---
# ConduitDLoop
Remove the filleted corners from conduits



## Use
		Looped conduits look nice, but are significantly more difficult to manipulate, because of all of their vertices.
		[[ConduitDLoop command|ConduitDLoop]] removes the filleted corners from all selected conduits.



## Procedure
		Select some previously looped [[MakeConduits command|conduits]],
		or polylines drawn on the layer "AVG_CONDUIT",
		and they will all have their fillets removed.
		
		
		The opposite command, [[ConduitLoop command|ConduitLoop]],
		causes the conduits to have fillets applied to their corners.



### Things you probably want to do with the conduits:
		
			- [[ConduitLoop command|Add fillets]] to the conduits
			- [[ConduitFillFromDev command|Label conduit contents]], as specified in [[DeviceManager command|DeviceManager]]
			- [[ConduitFill command|Label conduit contents]], specified manually
		
