---
type: AutoCADCommand
commandName: RKPower
blurb: Add power to a rack elevation drawing
aliases:
  - RKPower
tags:
  - AutoCADCommand
  - unreviewed
cmdAliases: 
categories:
  - Rack
  - Power
dwgtypes:
  - "[[AV-400 - Rack]]"
---
# RKPower
Add power to a rack elevation drawing




Draw a single power cable, to connect components in a rack drawing.
The created cable can be terminated with a power strip, or adjacent text


## Procedure
![[RKPower-Results.png|FloatRight]]

	<dl>
		<dt><span class=cmdPrompt>Specify first point or [Plug(start)/End]<End>: </span></dt>
		<dd>Specify a starting point.</dd>

		<dt><span class=cmdPrompt>Specify next point or [Plug(start)/Strip/Text/Undo/End]<End>: </span></dt>
		<dd>Specify the next point for the cable, or choose an option:

			<dl>
				<dt><span class=cmdPrompt>Plug</span></dt>
				<dd>Change which end of the cable will get the plug.</dd>

				<dt><span class=cmdPrompt>Strip</span></dt>
				<dd>Place a power strip.
				The next selected point will be the last point on the cable,
				and the start of the power strip.
				You will then be prompted for the other end of the power strip.
				</dd>

				<dt><span class=cmdPrompt>Text</span></dt>
				<dd>End the cable with text.
				The next selected point will be the last point on the cable,
				and the edge of the text.
				You will be presented with the MText editor interface.
				</dd>

				<dt><span class=cmdPrompt>Undo</span></dt>
				<dd>Undo the previous point selection,
				removing the previous point from the cable.</dd>

				<dt><span class=cmdPrompt>End</span></dt>
				<dd>End the cable without any adornment.
				Pressing <span class=keyboardKey>Enter</span> will cause this to happen as well.</dd>
			</dl>
		</dd>
	</dl>
