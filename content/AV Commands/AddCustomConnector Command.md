p---
type: AutoCADCommand
commandName: AddCustomConnector
blurb: Add a custom connector to a box panel
aliases:
  - AddCustomConnector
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
# AddCustomConnector
Add a custom connector to a box panel



{{note(text:All panel commands must be run from a drawing started from the "AVG PANEL MAKER.dwt" file.)}}


Connectors can be added to box style panels.
## Procedure

	<dl>
		<dt><span class=cmdPrompt>Select the panel to which you'd like to add a connector:</span></dt>
		<dd>Select a box panel to which you would like to add a connector.</dd>

		<dt>Select a connector type</dt>
		<dd>![[AddCustomConnector-Dialog.png|FloatRight]]
			Select the specific connector type to add.
			</dd>
			
		<dt><span class=cmdPrompt>Specify the center of the connector::</span></dt>
		<dd>Specify a location for the connector.
		This point represents the new insertion point for the connector and cutout blocks.
		This will almost always be the center of the hole.
		</dd>
	</dl>





## Things you probably want to do with the panel

	- [[PConfig command|Configure]] the connectors on the panel
	- [[Protate command|Rotate]] the panel (custom box panels only)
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
