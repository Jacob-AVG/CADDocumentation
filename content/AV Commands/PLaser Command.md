---
type: AutoCADCommand
commandName: PLaser
blurb: Prepare a panel block for laser engraving
aliases:
  - PLaser
tags:
  - AutoCADCommand
  - unreviewed
cmdAliases: 
categories:
  - Panel
  - Detail
  - Laser
dwgtypes:
  - "[[AV-500 - Panel]]"
---
# PLaser
Prepare a panel block for laser engraving



{{note(text:All panel commands must be run from a drawing started from the "AVG PANEL MAKER.dwt" file.)}}

![[PLaser-Before.png|Full]]
Upon running [[PLaser Command|PLaser]],
you will be presented with the following prompt:
<span class=cmdPrompt>Select objects:</span>
Select a panel.


The selected panel will be instantly copied to the right 30 units.
The copied panel will be exploded and the ex-contents of the panel will be sorted out and placed on proper layers for laser engraving.

![[PLaser-After.png|Full]]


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
