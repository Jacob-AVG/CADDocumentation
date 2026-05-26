---
type: AutoCADCommand
commandName: PRename
blurb: Rename a panel
aliases:
  - PRename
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
# PRename
Rename a panel



{{note(text:All panel commands must be run from a drawing started from the "AVG PANEL MAKER.dwt" file.)}}
Every panel has a name, which also happens to be the name of the block it is stored as.
The name can be changed using the built-in AutoCAD command [[rename command|rename]], however,
because of the way the blocks are created and managed, that would miss replacing the name in an attribute within the block.
[[PRename Command|PRename]] allows you to rename a panel.



## The PRename dialog
![[PRename-Dialog.png|FloatRight]]

	<dl>
		<dt><span class=cmdDialog>Old Panel Name</span></dt>
		<dd>Provide the name of a panel block to be renamed.</dd>

		<dt><span class=cmdDialogButton>Select panel block</span></dt>
		<dd>Allows you to select a panel block in your drawing, and it's name will be placed into the <span class=cmdDialog>Old Panel Name</span> text field.</dd>

		<dt><span class=cmdDialog>New Panel Name</span></dt>
		<dd>Provide a new name for the panel block.
		This name must be unique among all blocks in the current drawing.</dd>

		<dt><span class=cmdDialogButton>OK</span></dt>
		<dd>Accept the current settings and rename the panel</dd>

		<dt><span class=cmdDialogButton>Cancel</span></dt>
		<dd>Exit from the [[PRename command|PRename]] command, don't rename any panels.</dd>
	</dl>



## Things you probably want to do with the panel

	- [[PConfig command|Configure]] the connectors on the panel
	- [[Protate command|Rotate]] the panel (custom box panels only)
	- [[AddCustomConnector command|Add custom connectors]] to the panel (custom box panels only)
	- [[PConnMove command|Move connectors]] on the panel (custom box panels only)
	- [[PConnRotate command|Rotate connectors]] on the panel (custom box panels only)
	- [[PConnDelete command|Delete connectors]] from the panel (custom box panels only)
	- [[PClone command|Clone]] the panel to create a duplicate
	- [[PPLabel command|Label the panel]]
	- [[PCLabel command|Label connectors]] on the panel
	- [[PLink command|Create links]] between connectors
	- [[PClear command|Delete all engraving]] from the panel
	- [[PLaser command|Prep the panel]] for engraving
