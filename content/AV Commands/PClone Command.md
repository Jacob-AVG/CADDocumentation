---
type: AutoCADCommand
commandName: PClone
blurb: Create a copy of a panel block, with a new name
aliases:
  - PClone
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
# PClone
Create a copy of a panel block, with a new name



{{note(text:All panel commands must be run from a drawing started from the "AVG PANEL MAKER.dwt" file.)}}

Panels are created as blocks.
If you copy a panel block, and attempt to [[PCLabel Command|label]] the panel,
any changes you make to the new panel will affect the old panel as well.  That's how blocks work.
In order to copy the panel and create a new panel, you would have to copy the block definition and save it as a new block.
[[PClone Command|PClone]] allows you to very quickly create a clone of a panel.

## Procedure
![[PClone-Dialog.png|FloatRight]]

	
		- 
			<dl>
				<dt><span class=cmdPrompt>Select the panel to clone:</span></dt>
				<dd>Select an existing panel block that you would like to clone.</dd>
			</dl>
		

		- 
			<dl>
				<dt><span class=cmdDialog>Supply a new name for the panel:</span></dt>
				<dd>Specify a new name.  This must be a unique name among blocks in the current drawing.</dd>
			</dl>
		

		- Place the new panel block in the drawing.
	
	
The newly created panel block will be identical to the first in type, connector configuration, labelling, etc.




## Things you probably want to do with the panel

	- [[PConfig command|Configure]] the connectors on the panel
	- [[Protate command|Rotate]] the panel (custom box panels only)
	- [[AddCustomConnector command|Add custom connectors]] to the panel (custom box panels only)
	- [[PConnMove command|Move connectors]] on the panel (custom box panels only)
	- [[PConnRotate command|Rotate connectors]] on the panel (custom box panels only)
	- [[PConnDelete command|Delete connectors]] from the panel (custom box panels only)
	- [[PRename command|Rename]] the panel
	- [[PPLabel command|Label the panel]]
	- [[PCLabel command|Label connectors]] on the panel
	- [[PLink command|Create links]] between connectors
	- [[PClear command|Delete all engraving]] from the panel
	- [[PLaser command|Prep the panel]] for engraving
