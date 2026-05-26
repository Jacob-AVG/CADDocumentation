---
type: AutoCADCommand
commandName: PConnDelete
blurb: Allow the user to delete connector cutouts, the associated connector, and any associated links or labels and bars
aliases:
  - PConnDelete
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
# PConnDelete
Allow the user to delete connector cutouts, the associated connector, and any associated links or labels and bars



{{note(text:All panel commands must be run from a drawing started from the "AVG PANEL MAKER.dwt" file.)}}


Connectors on box panels can be deleted.

## Procedure

	<dl>
		<dt><span class=cmdPrompt>Select the connector to delete:</span></dt>
		<dd>Select a connector or it's hole on a box style panel.
		The connector, its cutout, and any associated links labels and bars will be deleted from the panel.</dd>
		<dd>Continue deleting connectors until you press <span class=keyboardKey>Enter</span>.</dd>
	</dl>



## Things you probably want to do with the panel

	- [[PConfig command|Configure]] the connectors on the panel
	- [[Protate command|Rotate]] the panel (custom box panels only)
	- [[AddCustomConnector command|Add custom connectors]] to the panel (custom box panels only)
	- [[PConnMove command|Move connectors]] on the panel (custom box panels only)
	- [[PConnRotate command|Rotate connectors]] on the panel (custom box panels only)
	- [[PClone command|Clone]] the panel to create a duplicate
	- [[PRename command|Rename]] the panel
	- [[PPLabel command|Label the panel]]
	- [[PCLabel command|Label connectors]] on the panel
	- [[PLink command|Create links]] between connectors
	- [[PClear command|Delete all engraving]] from the panel
	- [[PLaser command|Prep the panel]] for engraving
