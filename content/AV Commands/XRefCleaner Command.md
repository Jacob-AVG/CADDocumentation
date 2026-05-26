---
type: AutoCADCommand
commandName: XRefCleaner
blurb: Clean an xref, either this one or a bunch
aliases:
  - XRefCleaner
tags:
  - AutoCADCommand
  - unreviewed
cmdAliases:
  - XrefKilla
categories:
  - Cleanup
dwgtypes:
  - "[[AV-100 - Floorplan]]"
---
# XRefCleaner
Clean an xref, either this one or a bunch



{{helpNode(
	header:## Use|
	contents:
		Architectural backgrounds for floorplan drawings will come from a variety of sources.
		It is impossible for us to have control over those source's drawing standards,
		so backgrounds will be drawn in different ways.
		In order to standardize the look of architectural backgrounds, they must be cleaned.
)}}

{{helpNode(
	header:## Procedure|
	contents:
		
			
				- Specify the drawing mode in the {{headerLink(text:XREF Cleaner dialog|id:xrefclndlg)}}.
				- Select the specific XRef files in the {{headerLink(text:XREF File Selection dialog|id:xreffiledlg)}}.
				- Take a short break while [[XRefCleaner Command|XRefCleaner]] chugs away.
			
		

		{{helpNode(
			header:### The XREF Cleaner dialog|
			id:xrefclndlg|
			contents:
				![[XRefCleaner-Dialog-Start.png|FloatRight]]
				Background drawings can be cleaned in 1 of 2 ways:
					{{helpNode(
						header:<span class=cmdDialogButton>This drawing is an XREF</span>|
						contents:Click this if you are running from within the background file.
					)}}

					{{helpNode(
						header:<span class=cmdDialogButton>This drawing contains XREFs</span>|
						contents:Click this if you are running from within your floorplan drawing, where a background is inserted as an XREF.
					)}}
		)}}

		{{helpNode(
			header:### The XREF File Selection dialog|
			id:xreffiledlg|
			contents:
				![[XRefCleaner-Dialog-FileSelect.png|FloatRight]]
				If you selected <span class=cmdDialogButton>This drawing contains XREFs</span>,
				the drawing will be scanned, and any inserted XREFs will be listed in a dialog.
				Any drawings checked in this dialog will be processed individually.

				{{helpNode(
					header:<span class=cmdDialogButton>OK</span>|
					contents:Proceed to process the checked drawing files.
				)}}

				{{helpNode(
					header:<span class=cmdDialogButton>Cancel</span>|
					contents:Cancel the command, don't process any XREFs.
				)}}

				{{helpNode(
					header:<span class=cmdDialogButton>Select All</span>|
					contents:Check all of the drawings in the list box.
				)}}

				{{helpNode(
					header:<span class=cmdDialogButton>Clear All</span>|
					contents:Uncheck all of the drawings in the list box.
				)}}
		)}}

		
		Regardless of the method used, the end-goal is still the same:  Get everything to look grey.
		In order to accomplish that goal, the following changes will be made in each drawing file:
			
				- Set each layer's colour to 252.
				- Set each object's lineweight to "ByLayer".
				- Set each object's colour to "ByLayer".
				- Remove any colour overrides from Text, MText, or Dimension objects.
				- Remove any colour overrides from Dimension styles.
			
		
)}}
