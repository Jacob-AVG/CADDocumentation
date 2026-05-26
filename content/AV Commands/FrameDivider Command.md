---
type: AutoCADCommand
commandName: FrameDivider
blurb: Divide funcFrames for easy block alignment
aliases:
  - FrameDivider
tags:
  - AutoCADCommand
  - unreviewed
cmdAliases:
  - FrameDiv
  - FuncDiv
categories:
  - Layout
  - Alignment
dwgtypes:
  - "[[AV-200 - Riser]]"
  - "[[AV-300 - Functional]]"
  - "[[AV-500 - Panel]]"
  - "[[AV-600 - Detail]]"
---
# FrameDivider
Divide funcFrames for easy block alignment



While placing [[PutGear Command|functional gear]] into a drawing,
it can helpful to have some guidelines to go off of.
[[FrameDivider Command|FrameDivider]] creates horizontal and vertical guidelines on the layer "AVG_Instructions",
simplifying the process of aligning components.

The created divider lines,
when components are placed against them,
will cause the components to be evenly spaced.

## The FrameDivider dialog
![[FrameDividerDialog.png|FloatRight]]

	<dl>
		<dt><span class=cmdDialog>Rows and Columns</span></dt>
		<dd>
			<dl>
				<dt><span class=cmdDialog># of Rows:</span></dt>
				<dd>Specify the number of rows of divider lines.</dd>

				<dt><span class=cmdDialog># of Cols:</span></dt>
				<dd>Specify the number of columns of divider lines.</dd>
			</dl>
		</dd>

		<dt><span class=cmdDialog>Vertical line placement</span></dt>
		<dd>
			Specifies the horizontal placement of the vertical divider lines relative to the future functional gear.
			Select from one of the following:
			<dl>
				<dt><span class=cmdDialog>Input Connectors</span></dt>
				<dd>Functional gear placed with the insertion point against the vertical lines will be evenly spaced.</dd>

				<dt><span class=cmdDialog>Gear Frames</span></dt>
				<dd>Functional gear placed with the left edge of the frame against vertical lines will be evenly spaced.</dd>

				<dt><span class=cmdDialog>Centered</span></dt>
				<dd>Functional gear placed centered on the vertical lines will be evenly spaced.</dd>
			</dl>
		</dd>
	</dl>


![[FrameDivider.png|FloatRight]]
	
