---
type: AutoCADCommand
commandName: Protate
blurb: Rotate a panel by 90deg
aliases:
  - Protate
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
# Protate
Rotate a panel by 90deg



{{note(text:All panel commands must be run from a drawing started from the "AVG PANEL MAKER.dwt" file.)}}
![[Protate-Results.png|FloatRight]]
Immediately rotates the selected panel by 90 degrees in the clockwise direction.
All engraving will also be rotated with the panel, so you probably want to rotate before doing any labelling.


## Things you probably want to do with the panel

	- [[PConfig command|Configure]] the connectors on the panel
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
