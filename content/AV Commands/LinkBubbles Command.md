---
type: AutoCADCommand
commandName: LinkBubbles
blurb: Show or traverse the link between bubbles
aliases:
  - LinkBubbles
tags:
  - AutoCADCommand
  - unreviewed
cmdAliases:
  - Link
categories:
  - Bubbles
dwgtypes:
  - "[[AV-300 - Functional]]"
---
# LinkBubbles
Show or traverse the link between bubbles



Bubbles are placed as pairs, either with [[Bubbler Command|Bubbler]], [[SingleCable Command|SingleCable]], or [[MultiCable Command|MultiCable]].
Sometimes, when the drawing has become more complicated, you may lose track of where bubble pairs are relative to each other.
[[LinkBubbles Command|LinkBubbles]] provides a simple means of seeing where a bubble's sibling is.


## Procedure

	<dl>
		![[LinkBubbles-Temporary.png|FloatRight]]
		<dt><span class=cmdPrompt>Hover over a bubble to show the link, or <End>:</span></dt>
		<dd>Hovering your mouse over a bubble which has a sibling will cause a temporary dashed link line to appear,
		linking the selected bubble with it's sibling.</dd>


		
		
		![[LinkBubbles-Permanent.png|FloatRight]]
		Once you are hovering over a bubble, the prompt will change:
		<dt><span class=cmdPrompt>Left-click to show link, Right-click to traverse, or <End>:</span></dt>
		<dd>Left-clicking will change the link line to a solid line and make it permanent.</dd>
		<dd>Right-clicking will cause you to "traverse" the bubble link,
		panning the drawing over to the sibling bubble.</dd>

		
		Pressing <span class=keyboardKey>Enter</span> at any time will end the command.
	</dl>
