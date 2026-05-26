---
type: AutoCADCommand
commandName: RevisionManager
blurb: Manage revisions on all sheets in the current drawing
aliases: [RevisionManager]
tags: [AutoCADCommand,unreviewed]
cmdAliases: 
  - "RevMan"
  - "RevManager"
  - "RM"
categories: [Layout]
dwgtypes: 
 - "[[Any Drawing]]"
---
# RevisionManager
Manage revisions on all sheets in the current drawing




{{helpNode(header:## Use|
	contents:
		[[RevisionManager Command|RevisionManager]] manages a revision list across all drawings for a given project (same folder),
			and simplifies the assignment of revisions to individual sheets in the current drawing.
		Upon assigning revisions to sheets, and pressing <span class=cmdDialogButton>OK</span>, 
			all sheets in the current drawing will have their revisions updated to match the assigments from the dialog.
)}}
		
{{helpNode(header:## Procedure|
	contents:
		Revisions may be added or edited from the {{headerLink(text:main RevisionManager dialog|id:revmandlg)}}, 
			editing of revisions takes place in the {{headerLink(text:Revision Information dialog|id:revinfodlg)}}.
		Individual sheets from the current drawing may be selected in the {{headerLink(text:main RevisionManager dialog|id:revmandlg)}},
		in order to assign revisions to them.  Assignment takes place in the {{headerLink(text:Revision Assigment dialog|id:revassdlg)}}.
		
		{{helpNode(header:### The Main RevisionManager dialog|id:revmandlg|
			contents:
				![[RevisionManager-MainDialog.png|FloatRight]]
				
				{{helpNode(header:<span class=cmdDialog>Revisions</span>|
					contents:
						Displays a list of all the revisions available to be assigned to sheets.
						{{helpNode(header:<span class=cmdDialogButton>Add</span>|
							contents:
								Add a new revision to the list of revisions.
								Launches the {{headerLink(text:Revision Information dialog|id:revinfodlg)}} with the next available revision number.
						)}}
						
						{{helpNode(header:<span class=cmdDialogButton>Edit</span>|
							contents:
								Edit an existing revision's information.
								Launches the {{headerLink(text:Revision Information dialog|id:revinfodlg)}} with the selected revision's information.
						)}}
				)}}
				
				{{helpNode(header:<span class=cmdDialog>Sheets</span>|
					contents:
						Displays a list of all sheets in the current drawing, and the shows which of the 20 most recent revisions are assigned to each sheet.
						{{helpNode(header:<span class=cmdDialogButton>Select All</span>|
							contents:
								Select all sheets in the "Sheets" list.
						)}}
						
						{{helpNode(header:<span class=cmdDialogButton>Assign Revisions</span>|
							contents:
								Launches the {{headerLink(text:Revision Assigment dialog|id:revassdlg)}} for the sheets currently selected.
						)}}
				)}}
				
				{{helpNode(header:<span class=cmdDialogButton>OK</span>|
					contents:
						Save all changes made to the revision list out to the .xml file in the current drawing's directory.
						
						Apply the current revision assignments to all sheets in the drawing.
				)}}
				
				{{helpNode(header:<span class=cmdDialogButton>Cancel</span>|
					contents:
						Discard any changes made to either the revision list, or the assignments to sheets, and return to the drawing.
				)}}
		)}}
		
		{{helpNode(header:### The Revision Information dialog|id:revinfodlg|
			contents:
				![[RevisionManager-RevInfoDialog.png|FloatRight]]
				Display and allow editing of the issue and date for an individual revision.
				
				{{helpNode(header:<span class=cmdDialog>Rev#</span>|
					contents:
						Represents the revision number.  This value cannot be edited by the user, and is automatically generated for each new revision.
				)}}
				
				{{helpNode(header:<span class=cmdDialog>Issue</span>|
					contents:
						Represents the name of the revision.  
						This value will need to fit within the confines of the revision block on the titleblock, so be concise.
				)}}
				
				{{helpNode(header:<span class=cmdDialog>Date</span>|
					contents:
						Represents the date of issue for this revision.  The date format is MM/DD/YY.
						Pressing the calendar button to the right of the field allows you to select the date in an interactive calendar.
				)}}
				
				{{helpNode(header:<span class=cmdDialogButton>OK</span>|
					contents:
						Accept the changes made to the revision, and return to the {{headerLink(text:main RevisionManager dialog|id:revmandlg)}},
						where the revision list will be refreshed.
				)}}
				
				{{helpNode(header:<span class=cmdDialogButton>Cancel</span>|
					contents:
						Discard any changes made to the revision, and return to the {{headerLink(text:main RevisionManager dialog|id:revmandlg)}}.
				)}}
		)}}
		
		{{helpNode(header:### The Revision Assigment dialog|id:revassdlg|
			contents:
				![[RevisionManager-RevAssignerDialog.png|FloatRight]]
				The assignment of revisions to specific sheets occurs here.
				
				{{helpNode(header:<span class=cmdDialog>Revisions</span>|
					contents:
						This list of checkboxes represents each of the revisions from the revision list.
						Assign a revision to the previously selected sheet(s) by checking the box.
						If a specific revision is assigned to only some of the selected sheets, the red asterix will be displayed next to that revision.
						
						Only changes will be recorded from this dialog.
				)}}
				
				{{helpNode(header:<span class=cmdDialogButton>OK</span>|
					contents:
						Accept the revision assignment changes made, and apply them to the selected sheets.
						Return to the {{headerLink(text:main RevisionManager dialog|id:revmandlg)}},
						where the revision list will be refreshed.
				)}}
				
				{{helpNode(header:<span class=cmdDialogButton>Cancel</span>|
					contents:
						Discard any changes made to the revision assignments, 
						and return to the {{headerLink(text:main RevisionManager dialog|id:revmandlg)}}.
				)}}
		)}}
		
		{{helpNode(header:### Results|id:revmanresults|
			contents:
				![[RevisionManager-Results.png|FloatRight]]
				Revisions will be automatically created for each sheet in the current drawing.
		)}}
		
)}}
