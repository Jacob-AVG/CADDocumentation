---
type: AutoCADCommand
commandName: PConnMove
blurb: Move a custom connector within a box panel
aliases:
  - PConnMove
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
# PConnMove
Move a custom connector within a box panel



{{note(text:All panel commands must be run from a drawing started from the "AVG PANEL MAKER.dwt" file.)}}


Connectors on box style panels can be moved.
## Procedure

	<dl>
		<dt><span class=cmdPrompt>Select the connector to move:</span></dt>
		<dd>Select a connector (on a box panel) to be moved.</dd>

		<dt><span class=cmdPrompt>Specify where to move the connector to:</span></dt>
		<dd>Specify a new location for the connector.
		This point represents the new insertion point for the connector and cutout blocks.
		This will almost always be the center of the hole.
		</dd>

		

		Continue moving connectors until you press <span class=keyboardKey>Enter</span> or <span class=keyboardKey>Escape</span>.
	</dl>



## Things you probably want to do with the panel

	- [[PConfig command|Configure]] the connectors on the panel
	- [[Protate command|Rotate]] the panel (custom box panels only)
	- [[AddCustomConnector command|Add custom connectors]] to the panel (custom box panels only)
	- [[PConnRotate command|Rotate connectors]] on the panel (custom box panels only)
	- [[PConnDelete command|Delete connectors]] from the panel (custom box panels only)
	- [[PClone command|Clone]] the panel to create a duplicate
	- [[PRename command|Rename]] the panel
	- [[PPLabel command|Label the panel]]
	- [[PCLabel command|Label connectors]] on the panel
	- [[PLink command|Create links]] between connectors
	- [[PClear command|Delete all engraving]] from the panel
	- [[PLaser command|Prep the panel]] for engraving
