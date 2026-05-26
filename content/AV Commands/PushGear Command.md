---
type: AutoCADCommand
commandName: PushGear
blurb: Sends an altered functional block to the correct location, overwriting an existing block
aliases:
  - PushGear
tags:
  - AutoCADCommand
  - unreviewed
cmdAliases: 
categories:
  - Gear
dwgtypes:
  - "[[AV-300 - Functional]]"
---
## PushGear
Sends an altered functional block to the correct location, overwriting an existing block

---
In AutoCAD, a block is resident to a specific drawing,
meaning that changes made to the block in a drawing are not reflected in other instances of the block in other drawings, or in the source drawing.
[[PushGear Command|PushGear]] allows you to update the library definition of a functional gear block.

---
<span class=cmdPrompt>Select the gear to push to the library:</span> Select an existing functional block.
The block will be saved to the correct location in the library, overwriting the existing block definition, if it exists.

<span class=cmdPrompt>Created a block of size 38.117Kb</span> The command prompt now tells you the size of the block, which is of no value whatsoever to anybody.
{{note(text:This will NOT overwrite existing blocks in other drawings, that's not how blocks work.)}}

---
The following items cannot be pushed:
-  [[MakeCardFrame Command|Cardframes]]
- [[FlipGear Command|Flipped gear]]
	
