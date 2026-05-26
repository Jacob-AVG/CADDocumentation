---
type: AutoCADCommand
commandName: PNew
blurb: Create a new panel, store as a block in the drawing.
aliases:
  - PNew
tags:
  - AutoCADCommand
  - unreviewed
cmdAliases: 
categories:
  - Panel
  - Detail
dwgtypes:
  - "[[AV-500 - Panel]]"
---
# PNew
Create a new panel, store as a block in the drawing.



{{note(text:All panel commands must be run from a drawing started from the "AVG PANEL MAKER.dwt" file.)}}


![[PNew-Dialog-TypeSelector.png|FloatRight]]
Starts the process of designing the engraving a panel.
Allows you to select one of the following panel types to start building:

	- RU panels for racks
	- Gang panels for 1-5 gang boxes
	- Non-stock, leftover panels in our inventory
	- Custom panels for boxes of a variety of sizes
	- Decora cutouts (this isn't a very good command, something better is coming soon...



## RU panels for racks
![[PNew-Dialog-RU.png|FloatRight]]
Specify a name, and select the panel style you want to use.


## Gang panels for 1-5 gang boxes
![[PNew-Dialog-Gang.png|FloatRight]]
Specify a name, and select the panel style you want to use.


## Non-stock, leftover panels in our inventory
![[PNew-Dialog-NonStock.png|FloatRight]]
Specify a name, and select the panel style you want to use.


## Custom panels for boxes of a variety of sizes
![[PNew-Dialog-Box-Autofill.png|FloatRight]]
![[PNew-Dialog-Box.png|FloatRight]]
Specify a name, and select the panel style you want to use.
With custom box panels, you must also specify whether the box is surface- or flush-mounted.
If you select flush mounted, the created panel will have a 1/2" margin added all around.
Upon accepting the name and panel type, you will be presented with the connector creation method dialog.
With a custom box panel, you have the option of creating a blank panel, to which you can later add connectors,
using [[AddCustomConnector Command|AddCustomConnector]], or you can auto-fill the panel with D-Holes on a standard spacing.




## Decora cutouts
![[PNew-Dialog-Decora.png|FloatRight]]
Specify a name, and select which D-Hole cutouts you would like, from the following:
	
		- Both
		- Top
		- Bottom
		- None
	
	It seems, on closer inspection, that this tool doesn't allow you to set the rotation of the D-Holes.
	That's lame, and should be fixed.



Upon placing the panel into the drawing, the [[PConfig Command|PConfig]] command will immediately be triggered.





{{devNote(text:"#" is allowed in block names, but causes problems for the user.
"#" should NOT be in the PanelName field, and should be filtered when the user attempts to use it.)}}


## Things you probably want to do with the panel

	- [[PConfig command|Configure]] the connectors on the panel
	- [[Protate command|Rotate]] the panel (custom box panels only)
	- [[AddCustomConnector command|Add custom connectors]] to the panel (custom box panels only)
	- [[PConnMove command|Move connectors]] on the panel (custom box panels only)
	- [[PConnRotate command|Rotate connectors]] on the panel (custom box panels only)
	- [[PConnDelete command|Delete connectors]] from the panel (custom box panels only)
	- [[PClone command|Clone]] the panel to create a duplicate
	- [[PRename command|Rename]] the panel
	- [[PPLabel command|Label the panel]]
	- [[PCLabel command|Label connectors]] on the panel
	- [[PLink command|Create links]] between connectors
	- [[PClear command|Delete all engraving]] from the panel
	- [[PLaser command|Prep the panel]] for engraving
