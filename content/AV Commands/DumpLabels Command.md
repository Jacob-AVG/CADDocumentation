---
type: AutoCADCommand
commandName: DumpLabels
blurb: Dump labels into excel spreadsheets
aliases:
  - DumpLabels
tags:
  - AutoCADCommand
  - unreviewed
cmdAliases: 
categories:
  - DataDump
  - Labels
dwgtypes:
  - "[[AV-300 - Functional]]"
---
# DumpLabels
Dump labels into excel spreadsheets



{{warning(text:This tool requires Micosoft Excel in order to operate properly.)}}


## Procedure
	![[DumpLabels-ModeDialog.png|FloatRight]]
	[[DumpLabels command|DumpLabels]] allows for the extraction of wire labels from a functional drawing, into one or more excel spreadsheets.
		
			- Select the dump labels mode, {{headerLink(text:Grouped|id:dumplabelsgrouped)}} or {{headerLink(text:Simple|id:dumplabelssimple)}}
			- Select the labels you would like to export
		
	




### Grouped
		The Grouped [[DumpLabels command|DumpLabels]] mode allows the user to select some labels, 
			and export the labels to a number of spreadsheets, based upon the labeled cable's endpoint locations.
			
		First, you will select the labels that you want exported, then the dialog will appear.
			
		### The Grouped DumpLabels dialog
				![[DumpLabels-eXtremeOptionsDialog.png|FloatRight]]
				
				<span class=cmdDialog>Project Name:</span>Provide the project name.
							The value provided here will be placed in a specific cell in the spreadsheet,
							which will be placed into the header of the generated label sheets.
							Always preview printing of labels.  This value, if too long, can wrap down into the labels, which sucks.
							By default, this value will be extracted from the values set by [[SetProject command|SetProject]].
				
				
				<span class=cmdDialog>File Name Base:</span>Provide a base name for the excel files which will be generated.
								This field will already be filled in with "Labels - [DATE]", where [DATE] is the current date.
								You can change this to whatever you want, but you will get a warning about file overwriting if the value provided here generates a filename which already exists.
				
				
				<span class=cmdDialog>Rack</span>The selected wire labels will be analyzed to find "From" and "To" devices. 
								The list of devices will be displayed in this popup list, allowing you to select one as the "Rack".
								
				
				
				<span class=cmdDialog>Export Options</span>Use the checkboxes to select what labels you want to export.
								There is a preview of the generated file names for each category.
					
						<span class=cmdDialog>Rack-Rack</span>Refers to cables which only exist in the rack location.
										These cables do not go to other locations.
									2 copies of the generated sheet should be printed for the rack technician.
						
						
						<span class=cmdDialog>Rack-Field</span>Refers to cables which are pulled from the rack to a different location.
									2 copies of the generated sheet should be printed, one for the rack technician, one for the field technician.
						
						
						<span class=cmdDialog>Field</span>Refers to cables which don't go to the rack location.
									2 copies of the generated sheet should be printed for the field technician.
						
						
						<span class=cmdDialog>Loose</span>Refers to cables which didn't have associations to 2 devices in the functional drawing, but were still labeled.
									2 copies of the generated sheet should be printed, and sorted out on-site.
						
				
					
				<span class=cmdDialogButton>OK</span>Accept the settings on the dialog, and proceed to the export process.
				
			
				<span class=cmdDialogButton>Cancel</span>Exit the [[DumpLabels command|DumpLabels]] dialog without exporting any labels.
				
									
		




### Simple		
		The Simple [[DumpLabels command|DumpLabels]] mode allows the user to select some labels, 
		and one of each label string will all be exported to the same spreadsheet without doing any further analysis on the labels or their placements in the drawings.
		
		### The Simple DumpLabels dialog
				![[DumpLabelsDialog.png|FloatRight]]
				Displays a dialog, where you specify some file settings:
				
				<span class=cmdDialog>Project Name:</span>Provide the project name.
							The value provided here will be placed in a specific cell in the spreadsheet,
							which will be placed into the header of the generated label sheets.
							Always preview printing of labels.  This value, if too long, can wrap down into the labels, which sucks.
							By default, this value will be extracted from the values set by [[SetProject command|SetProject]].
				
				
				<span class=cmdDialog>File Name:</span>The labels file will be created from a template file, and stored in the same folder as the current drawing.
								Provide the file name in this field.
								{{devNote(text:The file should probably be put in the "Labels" folder in the current drawing's folder.)}}
				
				
				<span class=cmdDialog>Label Selection</span>It may not be desirable to export all labels every time.
								This setting allows you to choose how the export will work.
				
				
				<span class=cmdDialogButton>OK</span>Accept the settings on the dialog, and proceed to the export process.
				
				
				<span class=cmdDialogButton>Cancel</span>Exit the [[DumpLabels command|DumpLabels]] dialog without exporting any labels.
				
		
		
		If the Label Selection mode in the Simple dialog is "Some", you will now be presented with the following prompt:
		<span class=cmdPrompt>Select Objects:</span>, you can select whole frames, or everything by typing "All" at the prompt.
		Otherwise, all labels will be selected.
		
		
		At this point, all label values will be exported to an excel spreadsheet, saved in the drawing folder, and opened for viewing.
