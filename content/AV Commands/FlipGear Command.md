---
type: AutoCADCommand
commandName: FlipGear
blurb: Mirror the connectors in a piece of gear
aliases:
  - FlipGear
tags:
  - AutoCADCommand
  - unreviewed
cmdAliases: 
categories:
  - Gear
dwgtypes:
  - "[[AV-300 - Functional]]"
---
# FlipGear
Mirror the connectors in a piece of gear



## Use
		Generally, Aligned Vision Group functional blocks are built with inputs on the left, and outputs on the right.
		It isn't always convenient to have signal flow only from left to right, 
		there are times when it may be more efficient or clear if the signal flow is reversed.
		A good example of this is a touchpanel block, which usually has a single LAN connection drawn as output.
		If you wanted to place that touchpanel on the right side of the drawing, it would be more straightforward to have the LAN connection as input.
		
		[[FlipGear command|FlipGear]] allows you to swap the connectors from input to output and vice-versa, creating a one-off copy of the block in-place.



## Procedure
		![[FlipGear.png|FloatRight]]
		<span class=cmdPrompt>Select the block to flip:</span> - Select the functional component to flip.
		All connectors in the selected block will be flipped to the other side, and this will be saved as a new block.
		The new block is named "MANU ~ MODEL~Flip", and a small text entity on a non-plot layer is added to the inside of the block.
		The new block isn't [[PushGear command|pushed]] to the library.
		If you attempt to flip a flipped block, you will simply get the original block.
		
		Flipped gear blocks cannot be [[PushGear command|pushed]].
