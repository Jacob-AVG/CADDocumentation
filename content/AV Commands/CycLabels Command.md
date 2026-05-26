---
type: AutoCADCommand
commandName: CycLabels
blurb: Create labels from cable selection
aliases:
  - CycLabels
tags:
  - AutoCADCommand
  - unreviewed
cmdAliases:
  - CLAB
categories:
  - Labels
dwgtypes:
  - "[[AV-300 - Functional]]"
---
# CycLabels
Create labels from cable selection



{{note(text:Incrementing works differently for the [[CycLabels Command|CycLabels]] command.
When the label is incremented, the tool will move to the next prefix in the list.
Upon reaching the end of the prefix list, the tool will then increment the number, and go back to the start of the prefix list.)}}

## Procedure
- Specify labelling settings in the dialog.
	   - Select a cable to apply the current label to.
	   - Repeat step 2 until all necessary cables have been labelled.


## The Cyclic Labels dialog
![[CycLabelsDialog.png|FloatRight]]

	<dl>
		<dt><span class=cmdDialog>Empty labels</span></dt>
		<dd>Check this if you would like to create labels with no text in them.  The "label information" section will be disabled.</dd>

		<dt><span class=cmdDialog>Cable Prefixes:</span></dt>
		<dd>Specifies the prefixes to be used with the labels.
			<dl>
				<dt><span class=cmdDialogButton>Edit</span></dt>
				<dd>Edit the list of prefixes to be used.  This will display the prefix list dialog.</dd>
			</dl>
		</dd>

		<dt><span class=cmdDialog>Desired Cable Number:</span></dt>
		<dd>Specify the desired starting cable number.  The tool will automatically figure out what the next available number is, given the current prefix and starting number.
		This number will automatically increment while labelling cables.</dd>

		<dt><span class=cmdDialog>Use a set length</span></dt>
		<dd>Check this if you would like the tool to automatically pad the label out to a specific length</dd>
		<dt><span class=cmdDialog>(Consistent Length Edit box)</span></dt>
		<dd>Supply the target length in the edit box.</dd>

		<dt><span class=cmdDialog>Override Mode</span></dt>
		<dd>Defines the current override mode.  Select from the following options:
			<dl>
				<dt><span class=cmdDialog>Safe</span></dt>
				<dd>Never creates a duplicate label, will simply skip numbers if there is already a label with the current number.</dd>

				<dt><span class=cmdDialog>Confirm</span></dt>
				<dd>If the tool is about to create a duplicate label, will ask the user to confirm first.</dd>

				<dt><span class=cmdDialog>Override</span></dt>
				<dd>Doesn't give a shit, just creates labels regardless of duplication potential.</dd>
			</dl>
		</dd>

		<dt><span class=cmdDialog>Next available label:</span></dt>
		<dd>Provides a preview of the next available label.</dd>

		<dt><span class=cmdDialog>Label Creation</span></dt>
		<dd>Defines the current creation mode.  Select from the following options:
			<dl>
				<dt><span class=cmdDialog>Both (where allowed)</span></dt>
				<dd>Creates labels on both ends of the selected cable, or only the output if the cable is too short.</dd>

				<dt><span class=cmdDialog>Inputs only</span></dt>
				<dd>Creates only labels on inputs.  If the cable connects 2 inputs, both ends of the cable will be labelled.  If the cable connects 2 outputs, neither end will be labelled.</dd>
				
				<dt><span class=cmdDialog>Outputs only</span></dt>
				<dd>Creates only labels on outputs.  If the cable connects 2 outputs, both ends of the cable will be labelled.  If the cable connects 2 inputs, neither end will be labelled.</dd>
			</dl>
		</dd>
	</dl>


## The Cyclic Prefix List dialog
![[CycLabelsPrerfixes.png|FloatRight]]

	<dl>
		<dt><span class=cmdDialog>Prefixes</span></dt>
		<dd>Lists the prefixes to be used with the labels.</dd>

		<dt><span class=cmdDialogButton>Add</span></dt>
		<dd>Adds the contents of the adjacent text box to the Prefixes list.</dd>

		<dt><span class=cmdDialogButton>Delete</span></dt>
		<dd>Deletes the currently selected prefix from the Prefixes list.</dd>

		<dt><span class=cmdDialogButton>Clear</span></dt>
		<dd>Deletes all prefixes from the Prefixes list.</dd>

		<dt><span class=cmdDialogButton>OK</span></dt>
		<dd>Accept changes to the Prefixes list, and return the the CycLabels dialog.</dd>
	</dl>



## Actual labelling
![[CycLabels.png|FloatRight]]
Upon accepting the settings in the Labels dialog by clicking <span class=cmdDialogButton>OK</span>, you can start labelling cables.


<dl>
	<dt><span class=cmdPrompt>Select the cable to label - (L103): or [Skip/End]<End>:</span></dt>
	<dd>Select a [[SingleCable command|single-]] or [[MultiCable command|multi-cable]] to label.
	If you select a cable which doesn't currently have labels associated with it, the cable will be labelled with label blocks at either end of the cable.
	The tool will automatically increment the label number, according to the Override Mode setting from the dialog.
	The labels will be placed on the layer "AVG_Wire_ID_Text".
	</dd>
</dl>

## Options
<dl>
	<dt><span class=cmdPrompt>Skip</span></dt>
	<dd>Skip the number being shown in the prompt.  This will increment the label number, according to the Override Mode setting from the dialog.</dd>
	
	<dt><span class=cmdPrompt>End</span></dt>
	<dd>End the [[Labels command|Labels]] command.  Pressing <span class=keyboardKey>Enter</span> has the same effect.</dd>
</dl>

## Things you should NEVER to with the labels

	
		- Never delete one label without deleting it's sibling, if there is one.
		- Never copy labels onto other cables.  Those cables won't recognize their labelled-ness unless they are directly labelled.
		- Never move a label independent of the cable it was labelling.  Move them together if you ever do.
	


## Things you probably want to do with the labels

	
		- [[CLs command|Change]] the contents of labels one at a time.
		- [[ListLabels command|List]] the labels that are found in the current drawing.
		- [[LabelBalance command|Balance]] cables that only have one label.
		- [[FindUnlabeledCables command|Find]] unlabelled cables.
		- [[DumpLabels command|Dump]] labels to an excel spreadsheet, for brady label printing.
	
