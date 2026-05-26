---
type: AutoCADCommand
commandName: SDLabel
blurb: Source/Destination label.  Free-MText label that goes \"on\" a cable, near a connector or beside a label block
aliases:
  - SDLabel
tags:
  - AutoCADCommand
  - unreviewed
cmdAliases:
  - SDL
categories:
  - Cables
  - Labels
dwgtypes:
  - "[[AV-300 - Functional]]"
---
# SDLabel
Source/Destination label.  Free-MText label that goes \"on\" a cable, near a connector or beside a label block



Along with wire [[Labels Command|labels]],
which will be exported to create real cable labels,
functional wires should also be labelled in such a way that the destination is clear,
even if the cable joins a bundle, or routes through a bubble.
[[SDLabel Command|SDLabel]] creates these labels.


![[SDLabels.png|FloatRight]]
## Procedure

	
		- Select a cable
			OR
			Select a point
		- If you selected a point, Specify a direction
		- Specify a label, or use the AutoTexter mode to generate the labels
		- Repeat, or press <span class=keyboardKey>Enter</span> to end labelling
	



## Prompts

	<dl>
	<dt><span class=cmdPrompt>Select a cable or label or [Point/Autotext/Exit]<Exit>:</span></dt>
		<dd>Select a cable.
		The label will be created at the end of the cable closest to the point selected.
		It's direction will be infered from the cable's points.
		</dd>

		Or, you may have changed to <span class=cmdPrompt>Point</span> mode,

		![[SDLabelSide.png|FloatRight]]
		<dt><span class=cmdPrompt>Select a point or [Object/Autotext/Exit]<Exit>:</span></dt>
		<dd>Select a point.  You will then need to specify whether you are labelling an input or an output.
		This is useful for labelling connections on a piece of gear without any cables.
		</dd>
		
		
		<dt><span class=cmdPrompt>Point</span> or <span class=cmdPrompt>Object</span></dt>
		<dd>Change the object selection mode between point selection, and cable/label selection.</dd>
		
		<dt><span class=cmdPrompt>Normal</span></dt>
		<dd>Only available when in Autotext mode, this will change to normal mode,
		where you will provide the entire contents of the label at label creation.</dd>
		
		<dt><span class=cmdPrompt>Autotext</span></dt>
		<dd>Only available when in Normal mode, this will change to Autotexter mode, 
		where you provide prefix, suffix and number information, and the labels are automatically generated and incremented.</dd>
		
		<dt><span class=cmdPrompt>Options</span></dt>
		![[AutoTexter-Dialog.png|FloatRight]]
		<dd>Launches the Autotext options dialog, where prefix, suffix, and number information are provided.				
			<dl>
				<dt><span class=cmdDialog>Prefix:</span></dt>
				<dd>Supply a constant prefix.
				This prefix will be used at the beginning of all generated labels.</dd>

				<dt><span class=cmdDialog>Suffix:</span></dt>
				<dd>Supply a constant suffix.
				This suffix will be used at the end of all generated labels.</dd>
				
				<dt><span class=cmdDialog>Add Spaces</span></dt>
				<dd>Check this box to add spaces between the prefix, number, and suffix.</dd>

				<dt><span class=cmdDialog>Preview</span></dt>
				<dd>A preview of the first composed string will be displayed here, for preview purposes.</dd>

				<dt><span class=cmdDialog>Increment:</span></dt>
				<dd>Supply an amount by which the numerical component will be incremented at each step.
				The default value is 1, but you may provide any integer, even negative numbers.</dd>

				<dt><span class=cmdDialogButton>OK</span></dt>
				<dd>Upon accepting the current settings, you will proceed to the labelling stage.</dd>
			</dl>
		</dd>
		
		<dt><span class=cmdPrompt>Exit</span></dt>
		<dd>End the labelling process.  Pressing <span class=keyboardKey>Enter</span> or <span class=keyboardKey>Cancel</span> will also end the command.</dd>
		
		
		<dt>
	</dl>

	Upon creating the text, the text editor interface will be activated,
	and you are able to specify whatever label is required.


This command is a simpler version of [[SDLabels Command|SDLabels]]
