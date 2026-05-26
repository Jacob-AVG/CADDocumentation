---
type: AutoCADCommand
commandName: PConnRotate
blurb: Allow the user to rotate connector cutouts, and the associated connector
aliases:
  - PConnRotate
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
# PConnRotate
Allow the user to rotate connector cutouts, and the associated connector



{{note(text:All panel commands must be run from a drawing started from the "AVG PANEL MAKER.dwt" file.)}}


Connectors on box style panels can be rotated.
## Procedure

	<dl>
		<dt><span class=cmdPrompt>Select the connector to rotate:</span></dt>
		<dd>Select a connector on a box panel to be rotated.
		The selected connector and cutout will be rotated 90 degrees in the clockwise direction.</dd>
		<dd>Continue rotating connectors until you press <span class=keyboardKey>Enter</span>.</dd>
	</dl>



## Things you probably want to do with the panel

	- [[PConfig command|Configure]] the connectors on the panel
	- [[Protate command|Rotate]] the panel (custom box panels only)
	- [[AddCustomConnector command|Add custom connectors]] to the panel (custom box panels only)
	- [[PConnMove command|Move connectors]] on the panel (custom box panels only)
	- [[PConnDelete command|Delete connectors]] from the panel (custom box panels only)
	- [[PClone command|Clone]] the panel to create a duplicate
	- [[PRename command|Rename]] the panel
	- [[PPLabel command|Label the panel]]
	- [[PCLabel command|Label connectors]] on the panel
	- [[PLink command|Create links]] between connectors
	- [[PClear command|Delete all engraving]] from the panel
	- [[PLaser command|Prep the panel]] for engraving
