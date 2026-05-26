---
type: AutoCADCommand
commandName: ConduitLoop
blurb: Apply fillets to the corners of conduits
aliases:
  - ConduitLoop
tags:
  - AutoCADCommand
  - unreviewed
cmdAliases:
  - CLOOP
categories:
  - Conduit
dwgtypes:
  - "[[AV-200 - Riser]]"
---
# ConduitLoop
Apply fillets to the corners of conduits

## Use
After you have drawn all your conduits, it looks nice to have them all filleted.
ConduitLoop allows you to quickly fillet your conduits with a consistent and reasonable radius.

## Procedure
Select some [[Conduit|conduits]]
or polylines drawn on the layer "AVG_CONDUIT",
and they will all have a consistent fillet radius applied to their corners.


The opposite command, [[ConduitDLoop Command|ConduitDLoop]],
will remove the fillets from the corners of conduits.


- Like the [[LOOP Command|Loop]] command,
you should avoid running [[ConduitDLoop Command|ConduitDLoop]] on a conduit more than once.

- Unlike the [[LOOP Command|Loop]] command,
[[ConduitLoop Command|ConduitLoop]] does not apply any jumps, or loops,
so the name is actually really bad.




### Things you probably want to do with the conduits:

- [[ConduitDLoop Command|Remove fillets]] from the conduits
- [[ConduitFillFromDev Command|Label conduit contents]], as specified in [[DeviceManager Command|DeviceManager]]
- [[ConduitFill Command|Label conduit contents]], specified manually
		
