---
type: AutoCADCommand
commandName: PLink
blurb: Create panel links, using the clicking device
aliases:
  - PLink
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
# PLink
Create panel links, using the clicking device



{{note(text:All panel commands must be run from a drawing started from the "AVG PANEL MAKER.dwt" file.)}}

## Procedure
![[PLink-Results.png|FloatRight]]

	
		- 
			<dl>
				<dt><span class=cmdPrompt>Select the first connector to link (or a link to delete):</span></dt>
				<dd>Select a connector or cutout.</dd>
				<dd>OR</dd>
				<dd>Select an existing link, and it will be deleted.</dd>
			</dl>
		

		- 
			<dl>
				<dt><span class=cmdPrompt>Select the second connector to link:</span></dt>
				<dd>Select a connector adjacent to the first.
				A link will be immediately created between the two connectors.</dd>
			</dl>
		
	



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
	- [[PClear command|Delete all engraving]] from the panel
	- [[PLaser command|Prep the panel]] for engraving
