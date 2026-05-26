---
type: AutoCADCommand
commandName: ProjScreenEdit
blurb: Edit a projection screen block
aliases:
  - ProjScreenEdit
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
# ProjScreenEdit
Edit a projection screen block



{{helpNode(
	header:## Use|
	contents:Allows you to edit the properties for a projection screen created with [[ProjScreenMake Command|ProjScreenMake]].
)}}


{{helpNode(
	header:## Procedure|
	contents:
		
			
				- {{headerLink(text:Select a projection screen block|id:projscreeneditselect)}}
				- {{headerLink(text:Edit the projection screen properties in dialog|id:projscreeneditdlg)}}
			
		

		{{helpNode(
			header:### Select a projection screen block|
			id:projscreeneditselect|
			contents:
				{{helpNode(
					header:<span class=cmdPrompt>Select the projection screen to edit:</span>|
					contents:Select a projection screen block created with [[ProjScreenMake command|ProjScreenMake]].
				)}}
		)}}

  		{{helpNode(
  			header:### The Projection Screen Builder dialog|
  			id:projscreeneditdlg|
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
  )}}
