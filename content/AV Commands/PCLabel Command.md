---
type: AutoCADCommand
commandName: PCLabel
blurb: Create connector-level labels on the panel
aliases:
  - PCLabel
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
# PCLabel
Create connector-level labels on the panel



{{note(text:All panel commands must be run from a drawing started from the "AVG PANEL MAKER.dwt" file.)}}


## Procedure

	
		- Select the connector(s) on a panel to be labelled (or to edit or delete the label)
		- Choose the labelling mode, and settings
		- Provide the label text
	


## Select the connector(s) on a panel to be labelled

	<dl>
		<dt><span class=cmdPrompt>Select the starting connector (or some text to edit or delete) or <End>:</span></dt>
		<dd>Select a connector, or the associated cutout, inside of a panel block.
		If you type "E", or press <span class=keyboardKey>Enter</span>, you will end selection.</dd>

		<dt><span class=cmdPrompt>Select the ending connector or [Individual]<Individual>:</span></dt>
		<dd>Select the end connector.  You are selecting the connector at the other end of the series or group that you are labelling.
		You can select the same connector if you want to label just one, or press <span class=keyboardKey>Enter</span>
		</dd>
	</dl>


## Use the selection phase to edit or delete labels

	<dl>
		<dt><span class=cmdPrompt>Select the starting connector (or some text to edit or delete) or <End>:</span></dt>
		<dd>If you would like to edit or delete an existing connector label, select it, or it's bar, at this point in time.</dd>

		<dt><span class=cmdPrompt>Edit or Delete [Edit/Delete] <Edit>:</span></dt>
		<dd>Select either Edit or Delete.  Pressing <span class=keyboardKey>Enter</span> will select Edit.</dd>
		<dd>If you select Delete, the chosen label and any associated bars will be deleted.</dd>
		<dd>If you select Edit, the chosen label will be available for editing in a text editor dialog.
		Once the changes have been made, the label will be recreated in the panel, and bars will be added, if necessary.</dd>
	</dl>



## Choose the labelling mode, and settings
![[PCLabel-Dialog.png|FloatRight]]

	<dl>
		<dt><span class=cmdDialog>Mode</span></dt>
		<dd>There are 3 main ways of labelling connectors in a panel:
			<dl>
				<dt><span class=cmdDialog>Individual</span></dt>
				<dd>An individual label is a single label above a single connector.
				If you chose only one connector during connector selection, no other mode will be available in this dialog.
				Individual labels cannot be created with bars, but can be created with a box.
				</dd>

				<dt><span class=cmdDialog>Series</span></dt>
				<dd>Series labelling is used when a number of connectors should be labelled with a common base,
				but some incrementing portion as well.
				Series labels cannot be created with either bar or box.</dd>

				<dt><span class=cmdDialog>Group</span></dt>
				<dd>Group labelling is used when a number of connectors are all being labelled with a single note.
				Group labels may use bars or boxes.
				</dd>
			</dl>
		</dd>


		<dt><span class=cmdDialog>Row</span></dt>
		<dd>Specify the label row in which you would like to place a new label.
		The rows are arranged above the connectors as laid out on the dialog, row 1 is closest to the connectors.
		</dd>

		<dt><span class=cmdDialog>Bar</span></dt>
		<dd>![[PCLabel-Results-GroupBar.png|FloatRight]]
		Bars are spanning lines next to labels to show that this label applies to multiple connectors.
		Bars are available in Group mode only.</dd>

		
		<dt><span class=cmdDialog>Box</span></dt>
		<dd>![[PCLabel-Results-GroupBox.png|FloatRight]]
		Boxes are like Bars, but they completely enclose the connector(s) on the sides and bottom as well.
		Boxes are available in Individual, and Group modes only.</dd>

		<dt><span class=cmdDialog>OK</span></dt>
		<dd>Accept the settings, and proceed to provide the label text.</dd>

		<dt><span class=cmdDialog>Cancel</span></dt>
		<dd>Exit the dialog, don't label the selected connectors.</dd>
	</dl>



## Series Labelling Options
![[PCLabel-Dialog-Series-Config.png|FloatRight]]
Only if you are in Series mode, you will now be presented with the Series Label dialog:
	<dl>
		<dt><span class=cmdDialog>Label Prefix:</span></dt>
		<dd>Provide a common string which will be used at the beginning of each label.</dd>

		<dt><span class=cmdDialog>Starting #:</span></dt>
		<dd>Provide a starting number.  This number will be incremented by 1 for each label created.</dd>

		<dt><span class=cmdDialog>Label Suffix:</span></dt>
		<dd>Provide a common string which will be used at the end of each label.</dd>

		<dt><span class=cmdDialog>Add Spaces</span></dt>
		<dd>Check this box to add spaces between the prefix, number, and suffix.</dd>

		<dt><span class=cmdDialog>OK</span></dt>
		<dd>Accept the settings, label the connectors.</dd>

		<dt><span class=cmdDialog>Cancel</span></dt>
		<dd>Exit the dialog, don't label the selected connectors.</dd>
	</dl>



## Provide the label text
If you are in Individual or Group mode, you will now be presented with the text editor dialog above the selected connector(s).
Provide the label.  Once you accept the changes made to the text, it will be pushed into the panel block,
and bars or box will be created as necessary.

![[PCLabel-Results.png|Full]]



## Things you probably want to do with the panel

	- [[PConfig command|Configure]] the connectors on the panel
	- [[AddCustomConnector command|Add custom connectors]] to the panel (custom box panels only)
	- [[Protate command|Rotate]] the panel (custom box panels only)
	- [[PConnMove command|Move connectors]] on the panel (custom box panels only)
	- [[PConnRotate command|Rotate connectors]] on the panel (custom box panels only)
	- [[PConnDelete command|Delete connectors]] from the panel (custom box panels only)
	- [[PClone command|Clone]] the panel to create a duplicate
	- [[PRename command|Rename]] the panel
	- [[PPLabel command|Label the panel]]
	- [[PLink command|Create links]] between connectors
	- [[PClear command|Delete all engraving]] from the panel
	- [[PLaser command|Prep the panel]] for engraving
