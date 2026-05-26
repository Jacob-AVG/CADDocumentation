---
type: AutoCADCommand
commandName: PPLabel
blurb: Create Panel-level labels on the panel
aliases:
  - PPLabel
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
# PPLabel
Create Panel-level labels on the panel



{{note(text:All panel commands must be run from a drawing started from the "AVG PANEL MAKER.dwt" file.)}}
In addition to connector labels, it can be beneficial to label the panel itself.
This label is usually the name or id of the panel.
[[PPLabel Command|PPLabel]] simplifies the process of labelling the panel.


## The initial PPLabel dialog
![[PPLabel-Dialog-Start.png|FloatRight]]

	<dl>
		<dt><span class=cmdDialogButton>Corner</span></dt>
		<dd>Create a label in the corner of a panel.
		Launches the corner labelling dialog</dd>

		<dt><span class=cmdDialogButton>Free</span></dt>
		<dd>Create a label in an arbitrary location on the panel.</dd>
		
		<dt><span class=cmdDialogButton>Delete</span></dt>
		<dd>Allows you to select and delete any panel labels.</dd>

		<dt><span class=cmdDialogButton>Cancel</span></dt>
		<dd>Exit the [[PPLabel command|PPLabel]] command, don't do anything to any panel labels.</dd>
	</dl>



## The corner label dialog
![[PPLabel-Dialog-Corner.png|FloatRight]]

	<dl>
		<dt><span class=cmdDialog>Select corner(s)</span></dt>
		<dd>Select one or more corners to label.
		Each selected corner will be labelled with the same string.</dd>

		<dt><span class=cmdDialog>Use panel name</span></dt>
		<dd>If this is checked, the label will initially be created with the entire contents of the panel name.
		You are able to change the contents of the label before accepting it.</dd>
	</dl>



## The text justification dialog
![[PPLabel-Dialog-Free-Justification.png|FloatRight]]
When using the Free label mode, upon selecting a point, you must specify the text justification.


## Results
![[PPLabel-Results-Corner.png|FloatRight]]
Upon accepting the contents of the text, the label will be created and pushed into the panel block.


## Things you probably want to do with the panel

	- [[PConfig command|Configure]] the connectors on the panel
	- [[Protate command|Rotate]] the panel (custom box panels only)
	- [[AddCustomConnector command|Add custom connectors]] to the panel (custom box panels only)
	- [[PConnMove command|Move connectors]] on the panel (custom box panels only)
	- [[PConnRotate command|Rotate connectors]] on the panel (custom box panels only)
	- [[PConnDelete command|Delete connectors]] from the panel (custom box panels only)
	- [[PClone command|Clone]] the panel to create a duplicate
	- [[PRename command|Rename]] the panel
	- [[PCLabel command|Label connectors]] on the panel
	- [[PLink command|Create links]] between connectors
	- [[PClear command|Delete all engraving]] from the panel
	- [[PLaser command|Prep the panel]] for engraving
