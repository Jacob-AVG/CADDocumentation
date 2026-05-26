---
type: AutoCADCommand
commandName: ListDwgs
blurb: List all drawings as selected by the user
aliases:
  - ListDwgs
tags:
  - AutoCADCommand
  - unreviewed
cmdAliases: 
categories:
  - Files
  - Project
dwgtypes:
  - "[[AV-000 - General]]"
---
# ListDwgs
List all drawings as selected by the user



Managing a drawing list can be a pain.  [[ListDwgs Command|ListDwgs]] aims to fix this,
by allowing you to create a drawing list, or update an existing one,
based upon the contents of the layouts in the selected drawings.
## Procedure

	
		- Select drawing files to add to the list
		- Filter out the desired layouts from the file
		- Select which sheets to list and show in the drawing list
		- Place the drawing list block
	
	OR
	
		- Have an existing drawing list block selected before running [[ListDwgs command|ListDwgs]]
		- Allow the drawing list information to update
		- Make any desired changes to the drawing list
		- Update the block by clicking <span class=cmdDialogButton>OK</span>
	


## The ListDwgs dialog
![[ListDwgs-Dialog.png|FloatRight]]

	<dl>
		<dt><span class=cmdDialogButton>Add Drawing</span></dt>
		<dd>Opens a file selection window,
		allowing you to select multiple files whose sheets will be added to the list.</dd>

		<dt><span class=cmdDialogButton>Remove Sheets</span></dt>
		<dd>Completely deletes the currently selected sheets from the list.
		This is not the suggested method,
		as these sheets will be added back into the list automatically when you run [[ListDwgs command|ListDwgs]] on this list block later.
		Instead, use the "Use" option.</dd>

		<dt><span class=cmdDialog>Hyphenate Descriptions</span></dt>
		<dd>If this is checked, when the table is generated,
		The descriptions will adopt hyphens between each line extracted from the title block.</dd>

		<dt><span class=cmdDialogButton>Use</span></dt>
		<dd>Toggles the currently selected sheets' "Use" property.
		If a sheet has "Use" checked, it will be included in the drawing list block.</dd>

		<dt><span class=cmdDialogButton>Inc.</span></dt>
		<dd>Toggles the currently selected sheets' "Inc." property.
		If a sheet has "Inc." checked, it will be checked in the drawing list block.</dd>

		<dt><span class=cmdDialogButton>Move Up</span></dt>
		<dd>Move the currently selected sheets up in the list.</dd>
		
		<dt><span class=cmdDialogButton>Move Down</span></dt>
		<dd>Move the currently selected sheets down in the list.</dd>

		<dt><span class=cmdDialogButton>Add Blank Row</span></dt>
		<dd>Add a blank row to the list below the currently selected sheet.</dd>

		<dt><span class=cmdDialogButton>Create DWG List Table</span> or <span class=cmdDialogButton>Update DWG List Table</span></dt>
		<dd>Accept the changes to the drawing list, and create a new,
		or update the previously selected drawing list block.</dd>

		<dt><span class=cmdDialogButton>Cancel</span></dt>
		<dd>Discard any changes, don't create or update any drawing list blocks.</dd>
	</dl>

		


![[ListDwgs-Results.png|FloatRight]]
You are allowed to create as many different drawing list blocks as you would like.
