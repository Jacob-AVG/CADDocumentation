---
type: AutoCADCommand
commandName: PutFrames
blurb: Place multiple functional frames into model space
aliases:
  - PutFrames
tags:
  - AutoCADCommand
  - unreviewed
cmdAliases: 
categories:
  - Layout
  - Alignment
  - DataDump
dwgtypes:
  - "[[AV-300 - Functional]]"
  - "[[AV-400 - Rack]]"
  - "[[AV-500 - Panel]]"
  - "[[AV-600 - Detail]]"
---
# PutFrames
Place multiple functional frames into model space



## The PutFrames dialog
![[PutFramesDialog.png|FloatRight]]

	<dl>
		<dt><span class=cmdDialog>Starting State</span></dt>
		<dd>
			<dl>
				<dt><span class=cmdDialog>Starting DWG #:</span></dt>
				<dd>Supply the drawing number for the first functional frame.</dd>

				<dt><span class=cmdDialog>Suffix:</span></dt>
				<dd>Supply the suffix for the first functional frame.</dd>
			</dl>
		</dd>

		<dt><span class=cmdDialog>Dimensions</span></dt>
		<dd>
			<dl>
				<dt><span class=cmdDialog>Rows:</span></dt>
				<dd>Supply the number of rows of frames you would like to create.</dd>

				<dt><span class=cmdDialog>Frames per row:</span></dt>
				<dd>Supply the number of frames you would like to create in each row.</dd>
			</dl>
		</dd>

		<dt><span class=cmdDialog>DWG Increment</span></dt>
		<dd>Controls when the Drawing number will be incremented.
		By default, this is set to "By row", which will cause each row to be all one drawing number.
		</dd>

		<dt><span class=cmdDialog>Suffix Increment</span></dt>
		<dd>Controls when the suffix will be incremented.
		By default, this is set to "By frame",
		which will cause each new frame to be the next suffix.
		A new row causes the suffix to reset to the provided Suffix value.
		</dd>
		
		<dt><span class=cmdDialogButton>OK</span></dt>
		<dd>Accept the values and create functional frames as per the settings.</dd>

		<dt><span class=cmdDialogButton>Cancel</span></dt>
		<dd>Exit the command, don't create any functional frames.</dd>
	</dl>

	Upon accepting the values in the dialog, you must place the frames into modelspace.



![[PutFrames.png|FloatRight]]
The information stored in the functional frame is used in the following commands:
	
		- [[MakeLayoutFromLayoutFrames command|MakeLayoutFromLayoutFrames]]
		- [[PushFrameInfoToLayout Command|PushFrameInfoToLayout]]
		- [[GetInfoForLayout Command|GetInfoForLayout]]
		- [[MissingLayouts Command|MissingLayouts]]
		- [[Bubbler Command|Bubbler]]
		- The bubble option in [[SingleCable Command|single]] or [[MultiCable Command|multi]] cables.
		- [[DwgNumSwap Command|DwgNumSwap]]
	



This is a superior version of the command [[PutFrame Command|PutFrame]].

{{devNote(text:Placement of functional frames should be fixed based upon the drawing name.
This would simplify layout viewport locating, but might cause serious problems for users, I don't know.)}}
