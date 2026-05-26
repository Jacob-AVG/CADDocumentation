---
type: AutoCADCommand
commandName: PowerCommNotesOverride
blurb: Create overrides for the power/comm legend
aliases:
  - PowerCommNotesOverride
tags:
  - AutoCADCommand
  - unreviewed
cmdAliases: 
categories:
  - DevMan
  - Power
dwgtypes:
  - "[[AV-000 - General]]"
---
# PowerCommNotesOverride
Create overrides for the power/comm legend



The power and comm devices legend contains notes and footnotes.
The defaults can be changed using [[PowerCommNotesOverride Command|PowerCommNotesOverride]]
{{note(text:Once [[PowerCommNotesOverride Command|PowerCommNotesOverride]] has been run,
the power and comms table will be generated from the overridden notes.)}}


## The Power & Comm Notes Override Dialog
![[PowerCommNotesOverride-Dialog-Start.png|Full]]

	<dl>
		<dt><span class=cmdDialogButton>Edit Notes</span></dt>
		<dd>Edit the currently selected device's notes.
		Opens the Power and Comm Device Notes dialog.</dd>

		<dt><span class=cmdDialog>FootNotes</span></dt>
		<dd>
			<dl>
				<dt><span class=cmdDialogButton>Up</span></dt>
				<dd>Move the currently selected footnote up in the list.</dd>

				<dt><span class=cmdDialogButton>Down</span></dt>
				<dd>Move the currently selected footnote down in the list.</dd>
				
				<dt><span class=cmdDialogButton>Add</span></dt>
				<dd>Adds a new footnote to the power & comm override information.
				Opens the FootNote Editor dialog with empty information.</dd>

				<dt><span class=cmdDialogButton>Edit</span></dt>
				<dd>Edit the currently selected footnote.
				Opens the FootNote Editor dialog with the currently selected footnote's information.</dd>

				<dt><span class=cmdDialogButton>Delete</span></dt>
				<dd>Deletes the currently selected footnote.</dd>
			</dl>
		</dd>

		<dt><span class=cmdDialogButton>OK</span></dt>
		<dd>Upon accepting new overrides, the power and comms table will be updated.
		This is equivalent to running [[UpdateLegends command|UpdateLegends]].</dd>
	</dl>



## The Power and Comm Device Notes Editor
![[PowerCommNotesOverride-Dialog-NotesEditor.png|FloatRight]]

	<dl>
		<dt><span class=cmdDialogButton>Add</span></dt>
		<dd>Add a note to the device's legend listing.</dd>

		<dt><span class=cmdDialogButton>Edit</span></dt>
		<dd>Edit the currently selected legend listing.</dd>

		<dt><span class=cmdDialogButton>Delete</span></dt>
		<dd>Delete the currently selected legend listing.</dd>

		<dt><span class=cmdDialog>Backbox</span></dt>
		<dt><span class=cmdDialog>Cable</span></dt>
		<dt><span class=cmdDialog>Description and/or Notes</span></dt>
		<dd>Provide notes as desired for each of the above, or point to footnotes.</dd>

		<dt><span class=cmdDialogButton>OK</span></dt>
		<dd>Accept the current overrides for the current device.</dd>
	</dl>



## FootNote Editor Dialog
![[PowerCommNotesOverride-Dialog-FootNoteEditor.png|Full]]

	<dl>
		<dt><span class=cmdDialog>Number:</span></dt>
		<dd>Provide a footnote number.</dd>

		<dt><span class=cmdDialog>Note:</span></dt>
		<dd>Provide a note.</dd>
	</dl>


