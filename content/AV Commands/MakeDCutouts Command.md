---
type: AutoCADCommand
commandName: MakeDCutouts
blurb: Create an array of D-Cutout blanks/fillers
aliases:
  - MakeDCutouts
tags:
  - AutoCADCommand
  - unreviewed
cmdAliases: 
categories: 
dwgtypes:
  - "[[AV-500 - Panel]]"
---
# MakeDCutouts
Create an array of D-Cutout blanks/fillers



![[DCutouts.png|FloatRight]]
There are a number of different blanks or mounting blanks that occasionally need to be cut from P95 acrylic on the laser.
[[MakeDCutouts Command|MakeDCutouts]] simplifies this process.


## The MakeDCutouts dialog
![[MakeDCutoutsDialog.png|FloatRight]]

	<dl>
		<dt><span class=cmdDialog>Style</span><dt>
		<dd>
			<dl>
				<dt><span class=cmdDialog>Style:</span></dt>
				<dd>Select the desired style from the drop-down list.</dd>

				<dt><span class=cmdDialog>Hole Radius:</span></dt>
				<dd>If using the "Hole" style, specify a hole radius.</dd>
			</dl>
		</dd>

		<dt><span class=cmdDialog>Array</span></dt>
		<dd>The cutouts will be created in an array
			<dl>
				<dt><span class=cmdDialog>Fill Array</span></dt>
				<dd>If checked, you will specify a rectangle, which will be filled with blanks.</dd>

				<dt><span class=cmdDialog>Rows:</span></dt>
				<dd>Specify the number of rows required.</dd>

				<dt><span class=cmdDialog>Columns:</span></dt>
				<dd>Specify the number of columns required.</dd>
			</dl>
		</dd>

		<dt><span class=cmdDialogButton>OK</span></dt>
		<dd>Accept the current settings, and proceed to create the cutouts.</dd>

		<dt><span class=cmdDialogButton>Cancel</span></dt>
		<dd>Exit the command, don't create any cutouts.</dd>
	</dl>


When created, the cutouts will be on the proper layer for the laser to cut them out of P95 acrylic.
The cutouts will be spaced out properly for the laser width.

{{devNote(text:Crashes when style = "Hole" and no radius provided.)}}
