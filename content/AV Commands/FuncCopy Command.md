---
type: AutoCADCommand
commandName: FuncCopy
blurb: Copy and correct functional components
aliases: 
tags:
  - AutoCADCommand
  - unreviewed
cmdAliases:
  - FCopy
categories:
  - Gear
dwgtypes:
  - "[[AV-300 - Functional]]"
---
# FuncCopy
Copy and correct functional components





## Use
		Eventually, while drawing functional drawings, you will be tempted to copy components to save yourself time.
		Unfortunately, many of the functional elements are linked to each other in a variety of ways at creation, 
		and using the built-in [[copy command|copy]] will result in broken functional components.
		[[FuncCopy command|FuncCopy]] allows you to cleanly copy functional components, and have the new components properly linked.


## Procedure
		
			
				- {{headerLink(text:Select the components to be copied|id:funccopyselect)}}
				- {{headerLink(text:Select a base point|id:funccopybase)}}
				- {{headerLink(text:Select new points|id:funccopydest)}}
			
		
		
	### Select the components to be copied
			You will be presented with the following prompt:
				<span class=cmdPrompt>Select objects:</span>
				Select any components from the functional drawing which you would like to copy.
				You will be able to select nearly everything in the drawing, functional frames are excluded from the selection.
			The following special rules are applied to the selection:
				
					- If you select a bubble, the matching bubble will also be selected.
					- If you select a cable which traverses a bubble, the bubble and its sibling will also be selected.
					- If you select the polyline or text of a locBox, the other component will also be selected.
				
			
	
	
	### Select a base point
			You will be presented with the following prompt:
				<span class=cmdPrompt>Specify base point:</span>
				Select a base point.  
				
				
			If you are copying from one frame to another, it's a REALLY good idea to select a corner of a frame, the simplify placement.
	
	
	### Select a new point
			You will be presented with the following prompt:
				<span class=cmdPrompt>Specify second point:</span>
				Select a second point. 

			![[FuncCopy-BadPointWarning.png|FloatRight]]
			The placement of components will be analyzed, and if any of the selected components would land outside of any frame, you will be presented with the following dialog:
			
			
			The objects will be copied from the basepoint to the selected point.
			Keep selecting points to create more copies of the original selection.
	


### What is affected?
		The following are the things that are fixed when using [[FuncCopy command|FuncCopy]]:
			<dl>
				<dt>Bubbles</dt>
				<dd>Bubbles are handled in pairs.  
				Each new bubble pair will have a new bubble letter assigned, and have their internal link corrected.</dd>
				
				<dt>Cables</dt>
				<dd>Cables will have their association to a label removed, so they can be labelled.</dd>
				
				<dt>Cables that traverse bubbles</dt>
				<dd>Cables that traverse bubbles are handled in pairs.
				Each new cable pair will have their internal link corrected, as well as the link to each individual bubble.
				</dd>
				
				<dt>Location boxes</dt>
				<dd>Location box polylines and text will have their internal link corrected.</dd>
				
				<dt>Device blocks</dt>
				<dd>Device blocks will have their ID reset to octothorpe, "#".</dd>
			</dl>				
		
