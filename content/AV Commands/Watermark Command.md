---
type: AutoCADCommand
commandName: Watermark
blurb: Apply watermarks to selected layouts in the current drawing
aliases: [Watermark]
tags: [AutoCADCommand,unreviewed]
cmdAliases:
categories: [Layout]
dwgtypes: 
 - "[[Any Drawing]]"
---
# Watermark
Apply watermarks to selected layouts in the current drawing







		
		
{{helpNode(header:## Use|
	contents:
		![[Watermark-Results.png|FloatRight]]
		It may be desirable to mark drawings with a watermark across the page. 
		[[Watermark Command|Watermark]] allows you to quickly manage watermarks across all layouts in the current drawing.
)}}

{{helpNode(
	header:## Procedure|
	contents:
		The watermark command takes place entirely within some dialogs.  You will:
			
				- Select the layouts to which you would like to add a watermark in the {{headerLink(text:main watermark dialog|id:mainwatermarkdlg)}}
				- Edit the contents of the watermark in the {{headerLink(text:watermark editor dialog|id:watermarkeditor)}}
			
		
		
		{{helpNode(
			header:### The main watermark dialog|
			id:mainwatermarkdlg|
			contents:
				![[Watermark-MainDialog.png|FloatRight]]
				This dialog displays a list of all paperspace layouts found within the current drawing, 
				along with any watermark that appears on that sheet.
				
				{{helpNode(
					header:<span class=cmdDialog>Select</span>|
					contents:
						{{helpNode(
							header:<span class=cmdDialogButton>All</span>|
							contents:Select all sheets in the sheet list.
						)}}
						
						{{helpNode(
							header:<span class=cmdDialogButton>Invert</span>|
							contents:Invert the current selection.  
							All sheets that are selected will no longer be selected.
							All sheets that are not selected will now be selected.
						)}}
						
						{{helpNode(
							header:<span class=cmdDialogButton>None</span>|
							contents:Clear the sheet selection so none are selected.
						)}}
				)}}
				
				{{helpNode(
					header:<span class=cmdDialog>Sheet</span>|
					contents:Displays the list of each sheet in the current drawing, along with any watermark that appears on that sheet.
							Sheets may be selected directly from this list.
				)}}
				
				{{helpNode(
					header:<span class=cmdDialogButton>Edit</span>|
					contents:Edit the currently selected sheets' watermark, in the {{headerLink(text:watermark editor dialog|id:watermarkeditor)}}.
				)}}
				
				{{helpNode(
					header:<span class=cmdDialogButton>Clear</span>|
					contents:Remove the watermarks from the currently selected sheets.
				)}}
				
				{{helpNode(
					header:<span class=cmdDialogButton>OK</span>|
					contents:Accept changes to the watermarks, close the dialog, and create the watermarks for each sheet, as specified.
				)}}
				
				{{helpNode(
					header:<span class=cmdDialogButton>Cancel</span>|
					contents:Discard any changes to the watermarks, close the dialog, don't make any changes to watermarks on sheets.
				)}}
		)}}
		
		{{helpNode(
			header:### The watermark editor dialog|
			id:watermarkeditor|
			contents:
				![[Watermark-EditDialog.png|FloatRight]]
				This dialog will be displayed when editing watermarks.  
				Provide text in the edit box, and press <span class=cmdDialogButton>OK</span> to apply the watermark to the previously selected sheets.
				Pressing <span class=cmdDialogButton>Cancel</span> will discard any change, and return you to the {{headerLink(text:main watermark dialog|id:mainwatermarkdlg)}}.
				
		)}}
}}
