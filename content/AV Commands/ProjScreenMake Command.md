---
type: AutoCADCommand
commandName: ProjScreenMake
blurb: Make a projection screen detail
aliases:
  - ProjScreenMake
tags:
  - AutoCADCommand
  - unreviewed
cmdAliases: 
categories:
  - Planning
  - Detail
  - Unfinished
dwgtypes:
  - "[[AV-600 - Detail]]"
---
# ProjScreenMake
Make a projection screen detail



{{helpNode(
	header:## Use|
	contents:
		The purpose of this command seems to be to create a drawing of a projection screen,
		in front elevation and section.  It currently only draws the front elevation.
		
		
		One possible use for this command would be to complement the command [[PTDCalc Command|PTDCalc]] with the ability to draw a projection screen.
)}}


{{helpNode(
	header:## Procedure|
	contents:
		
			
				- {{headerLink(text:Set the projection screen properties in dialog|id:projscreenmakedlg)}}
				- {{headerLink(text:Place the screen|id:projscreenmakeplace)}}
			
		
		

  		{{helpNode(
  			header:### The Projection Screen Builder dialog|
  			id:projscreenmakedlg|
  			contents:
  				![[ProjScreenMake-Dialog.png|FloatRight]]

  				{{helpNode(
  					header:<span class=cmdDialog>Case</span>|
  					contents:
  						Define the physical properties of the projection screen case.

  						{{helpNode(
  							header:<span class=cmdDialog>Width</span>|
  							contents:Provide the width of the projection screen case.
  						)}}
  						
  						{{helpNode(
  							header:<span class=cmdDialog>Height</span>|
  							contents:Provide the height of the projection screen case.
  						)}}
  						{{helpNode(
  							header:<span class=cmdDialog>Depth</span>|
  							contents:Provide the depth of the projection screen case.
  						)}}
  				)}}

  				{{helpNode(
  					header:<span class=cmdDialog>Screen</span>|
  					contents:
  						Define the physical properties of the projection screen.

  						{{helpNode(
  							header:<span class=cmdDialog>Offset from Case Center</span>|
  							contents:
  								Define the placement of the center of the screen relative to the center of the case.

  								{{helpNode(
  									header:<span class=cmdDialog>Left-Right (Left = +)</span>|
  									contents:Provide the left-right center offset.
  												A positive number represents the screen center being left of the case center.
  								)}}

  								{{helpNode(
  									header:<span class=cmdDialog>Front-Back (Front = +)</span>|
  									contents:Provide the front-back center offset.
  												A positive number represents the screen center being in from of the case center.
  								)}}
  						)}}

  						{{helpNode(
  							header:<span class=cmdDialog>Visible Surface</span>|
  							contents:
  								Define the size of the visible surface of the projection screen.

  								{{helpNode(
  									header:<span class=cmdDialog>Visible Width</span>|
  									contents:Provide the width of the screen's visible surface.
  								)}}

  								{{helpNode(
  									header:<span class=cmdDialog>Visible Height</span>|
  									contents:Provide the height of the screen's visible surface.
  								)}}
  						)}}

  						{{helpNode(
  							header:<span class=cmdDialog>Borders</span>|
  							contents:
  								Define the size of the borders around the visible surface.

  								{{helpNode(
  									header:<span class=cmdDialog>Top Border</span>|
  									contents:Provide the width of the border above the visible surface.
  								)}}
  								
  								{{helpNode(
  									header:<span class=cmdDialog>Bottom Border</span>|
  									contents:Provide the width of the border below the visible surface.
  								)}}

  								{{helpNode(
  									header:<span class=cmdDialog>Side Border</span>|
  									contents:Provide the width of the border to the left and right of the visible surface.
  								)}}

  						)}}

  						{{helpNode(
  							header:<span class=cmdDialog>Bar</span>|
  							contents:
  								Define the size of the bar.

  								{{helpNode(
  									header:<span class=cmdDialog>Bar Width</span>|
  									contents:Provide the width of the bar.
  								)}}

  								{{helpNode(
  									header:<span class=cmdDialog>Bar Height</span>|
  									contents:Provide the height of the bar.
  								)}}
  						)}}
  				)}}


  				{{helpNode(
  					header:<span class=cmdDialogButton>OK</span>|
  					contents:Accept the current settings, and build a projection screen.
  				)}}

  				{{helpNode(
  					header:<span class=cmdDialogButton>Cancel</span>|
  					contents:Discard any changes, exit the command, don't create or edit any projection screens.
  				)}}
  		)}}


  		{{helpNode(
  			header:### Place the screen|
  			id:projscreenmakeplace|
  			contents:
  				![[ProjScreenMake-Results.png|FloatRight]]
  				Place the screen in modelspace.  It is created as a block.  Don't explode it.

  				The created projection screen block can be edited, using the command [[ProjScreenEdit Command|ProjScreenEdit]].
  		)}}
  )}}
