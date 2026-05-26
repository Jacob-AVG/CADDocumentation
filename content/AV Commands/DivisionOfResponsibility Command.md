---
type: AutoCADCommand
commandName: DivisionOfResponsibility
blurb: Create, edit, or update a Division of Responsibilities table block
aliases:
  - DivisionOfResponsibility
tags:
  - AutoCADCommand
  - unreviewed
cmdAliases:
  - DoR
categories:
  - Legends
dwgtypes:
  - "[[AV-000 - General]]"
---
# DivisionOfResponsibility
Create, edit, or update a Division of Responsibilities table block



## Procedure
	[[DivisionOfResponsibility command|DivisionOfResponsibility]] manages the division of various project-related responsibilities,
	and creates a table displaying those responsibilities.  This should only ever be run from the "AV-000*" drawing file.
	These responsibilities are managed in a series of dialogs:
		
			- Manage the overall list of devices in the {{headerLink(text:Division of Responsibilities dialog|id:divrespdlg)}}
			- Edit individual items in the {{headerLink(text:Edit Item of Work dialog|id:divitemdlg)}}
			- Import items from the source database in the {{headerLink(text:Division Import dialog|id:divimportdlg)}}
		
	


### The Division of Responsibilities dialog
		![[DivisionOfResponsibility-Dialog.png|FloatRight]]
		Displays a list of all Items of work for the current project, allowing you to change the order, add, import, edit or delete individual items,
		or change the column headings.

		<span class=cmdDialog>Item of Work</span>
				Displays a list of all Items of Work for the current project.
		

		<span class=cmdDialog>AV Contractor</span> / <span class=cmdDialog>Electrical Contractor</span> / <span class=cmdDialog>General Contractor</span> / <span class=cmdDialog>Client</span>
				Each individual column's header may be overridden.
				Supply custom column header text in the field provided,
				and that custom header will be used in the DoR table.
				Internal dialog headers may still use the generic name.
		

		<span class=cmdDialogButton>Use</span>
				Click this button to toggle whether the currently selected items will be used in the generated DoR table block.
				
		
				
		<span class=cmdDialogButton>Import from Source</span>
				Click this button to import items of work from the DoR source file.
				Launches the {{headerLink(text:Division Import dialog|id:divimportdlg)}}.
		

		<span class=cmdDialogButton>New Item</span>
				Click this button to create a new item of work.
				Launches the {{headerLink(text:Edit Item of Work dialog|id:divitemdlg)}} empty.
		
		
		<span class=cmdDialogButton>Clone Item</span>
				Click this button to create a new item of work, duplicating the responsibilities of the selected item of work, 
				and launches the {{headerLink(text:Edit Item of Work dialog|id:divitemdlg)}} with the new item's information filled in.
				You will need to provide a name for the new item of work.
		
		
		<span class=cmdDialogButton>Add Blank Row</span>
				Click this button to add a blank row below the currently selected row.
				This will be rendered on the generated DoR table block as an empty row with no text.
				
		

		<span class=cmdDialogButton>Edit Item</span>
				Click this button to edit the currently selected item of work.
				Launches the {{headerLink(text:Edit Item of Work dialog|id:divitemdlg)}} with the current item's information filled in.
				Double-clicking an item in the <span class=cmdDialog>Item of Work</span> listbox will also launch the item editor.
				
		

		<span class=cmdDialogButton>Delete Item</span>
				Click this button to delete the currently selected item of work from the list.
				The item will be removed from the list, and won't appear in the DoR table.
				Items can be retrieved using <span class=cmdDialogButton>Import from Source</span>.
		

		<span class=cmdDialogButton>Export to CSV</span>
				Exports the current division of responsibilities table information as currently displayed in the dialog,
				to a text file in tab-delimited format, ready to be pasted into an excel spreadsheet.
		

		<span class=cmdDialogButton>Move Up</span> / <span class=cmdDialogButton>Move Down</span>
				Move the currently selected item of work up or down in the list.
				This affects the order of the created DoR table.
		

		<span class=cmdDialogButton>OK</span>
				Accept any changes made to the division of responsibilities,
				save the changes to the modelspace of the current drawing,
				and update the DoR table block.
				
		

		<span class=cmdDialogButton>Cancel</span>
				Discard any changes made to the division of responsibilities,
				and exit the command.
		


### The Edit Item of Work dialog
		![[DivisionOfResponsibility-EditItem-Dialog.png|FloatRight]]
		An individual Item of Work's information is edited in the Edit Item of Work dialog.
		New items are also defined here.
		

		<span class=cmdDialog>Item of Work</span>Provide a short description of the Item of Work.  This should be unique for each item.
		

		<span class=cmdDialog>AV Contractor</span> / <span class=cmdDialog>Electrical Contractor</span> / <span class=cmdDialog>General Contractor</span> / <span class=cmdDialog>Client</span>
				Each division may be responsible for some part of the Item of Work:
					<span class=cmdDialog>Provide (All)</span>This division is entirely responsible for the Item of Work.
					

					<span class=cmdDialog>Supply</span>Provide the required equipment or accessories for the Item of Work.
					

					<span class=cmdDialog>Install</span>Physically install the required equipment or accessories for the Item of Work.
					

					<span class=cmdDialog>Terminate</span>Perform the electrical or A/V terminations at the equipment or accessories for the Item of Work.
					

					<span class=cmdDialog>Commission</span>Test and troubleshoot the equipment or accessories for the Item of Work.
					
					
				Specify the responsibilities for each division.
				Note that the "Client" column will only ever be created if the "Client" is either assigned a responsibility, or a Notes override provided,
				on at least 1 Item of Work.

				<span class=cmdDialog>Notes</span>Provide any custom notes for the Item of Work.
					By default, the notes will be constructed from the selections of responsibilities,
					unless you provide notes here.
				
		

		<span class=cmdDialogButton>OK</span>Accept any changes to the Item of Work, save its changes to the list, and return to the {{headerLink(text:Division of Responsibilities dialog|id:divrespdlg)}}
		

		<span class=cmdDialogButton>Cancel</span>Discard any changes to the Item of Work, return to the {{headerLink(text:Division of Responsibilities dialog|id:divrespdlg)}}
		


### The Division Import dialog
		![[DivisionOfResposibility-Import-Dialog.png|FloatRight]]
		<span class=cmdDialog>Items of Work</span>Displays a list of all Items of Work found in the source which are not already part of this drawing's Division or Responsibilities,
			and allows you to import them into this drawing.
			Multiple items may be selected at any time.
			
		

		<span class=cmdDialogButton>Import Selection</span>Import the currently selected Items of Work from the source, and return to the {{headerLink(text:Division of Responsibilities dialog|id:divrespdlg)}}.
		
		
		<span class=cmdDialogButton>Cancel</span>Do not import the any Items of Work from the source, and return to the {{headerLink(text:Division of Responsibilities dialog|id:divrespdlg)}}.
		


### Results
		![[DivisionOfResponsibility-Results.png|FloatRight]]
		Upon accepting the Division of Responsibilities in the {{headerLink(text:Division of Responsibilities dialog|id:divrespdlg)}},
		the DoR table block will automatically be updated, or you will be asked to place the block if it isn't already in modelspace.
