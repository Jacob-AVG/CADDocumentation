---
type: AutoCADCommand
commandName: PutAllGear
blurb: Place one of every piece of functional gear
aliases:
  - PutAllGear
tags:
  - AutoCADCommand
  - unreviewed
cmdAliases: 
categories:
  - Gear
  - Blocks
  - Danger
dwgtypes:
  - "[[AV-300 - Functional]]"
---
# PutAllGear
Place one of every piece of functional gear



![[PutAllGear.png|Full]]
Places one instance of every functional gear block in our library, into the current drawing.
It is not generally a good idea to do this, as it takes a long time, adds a lot of stuff to your drawing that you probably won't use, and is very likely to crash AutoCAD.
Reasons this command would get used:
- Identify problem blocks which may not insert for others when using [[PutGear Command|PutGear]]
- See, at a glance, what a number of blocks look like together.
- Identify strange blocks that people have made that don't quite conform to the functional block standards *cough**cough* DV *cough**cough*.

