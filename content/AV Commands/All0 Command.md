---
type: AutoCADCommand
commandName: All0
blurb: Set everything to the zero layer
aliases: [All0]
tags: [AutoCADCommand,unreviewed]
cmdAliases:
categories: [Layer, 0]
dwgtypes: 
  - "[[Any Drawing]]"
---
# All0
Set everything to the zero layer



## Use
		It may be desirable to put ALL objects in the current drawing on the layer "0".
		This is usually only desired in block drawings.
		
		{{note(text:This command will literally move EVERYTHING in the current drawing to the "0" layer.
		All layers will be thawed and unlocked, so even if there were non-visible objects, they will ALL be moved.
		If you don't want to affect everything, and you likely don't, you probably want [[BlockDestroyer command|BlockDestroyer]].)}}



## Procedure
		Upon launching [[All0 command|All0]], the following steps will be performed:
		
			- Turn on all layers
			- Thaw all layers
			- Unlock all layers
			- For each block definition in the drawing (this includes ModelSpace),
				
					- For each object in the block definition,
						
							- Put the object on the layer "0".
						
					
				
			
		
