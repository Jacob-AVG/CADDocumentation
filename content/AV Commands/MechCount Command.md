---
type: AutoCADCommand
commandName: MechCount
blurb: Count WB mechanical blocks
aliases:
  - MechCount
tags:
  - AutoCADCommand
cmdAliases: 
categories:
  - Mechanical
  - DataDump
dwgtypes:
  - "[[AV-600 - Detail]]"
---
# MechCount
Count WB mechanical blocks

---

![[MechCount-Results.png|FloatRight]]Count mechanical blocks placed through the following commands:
- [[BoltPutter Command|BoltPutter]]
- [[PutShackle Command|PutShackle]]
- [[PutLink Command|PutLink]]
- [[PutSling Command|PutSling]]
- [[PutTurnbuckle Command|PutTurnbuckle]]
- [[RiggingStack Command|RiggingStack]]
- [[RiggingStack3d Command|RiggingStack3d]]	
The compiled count will be output to a text file.