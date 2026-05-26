---
type: AutoCADCommand
commandName: UpgradeEquipmentAttributesLocal
blurb: Upgrade the attributes in all functional blocks in the current drawing
aliases:
  - UpgradeEquipmentAttributes
tags:
  - AutoCADCommand
cmdAliases: 
categories:
  - Blocks
dwgtypes:
  - "[[AV-300 - Functional]]"
---
# UpgradeEquipmentAttributes
`= this.blurb `


## Use 
This command will be updated as needed, so it will likely have more than one use, or purpose. 

### February 2024
It was decided that the attributes on the [[Equipment Block|functional blocks]] had become stale. We rarely, if ever, put IP addresses into blocks, so why would we have a reserved IP attribute. The same is roughly true of the ID attribute, which was, I believe, originally for things like touchpanels.
Perhaps it made more sense on only some blocks, like touchpanels, cresnet devices, etc.

But I was finding that people were using those attributes for things that weren't either of those properties, and that a more general-use notes attribute would be more useful. So I updated [[MakeGear Command|MakeGear]] to create only a single multi-line Notes attribute. 

UpgradeEquipmentAttributes updates equipment in the current drawing


