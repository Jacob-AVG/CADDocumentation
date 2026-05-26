---
type: AutoCADCommand
commandName: DelPoints
blurb: Delete all points in the drawing
aliases: [DelPoints]
tags: [AutoCADCommand,unreviewed]
cmdAliases:
categories: [Cleanup, Points]
dwgtypes: 
  - "[[Any Drawing]]"
---
# DelPoints
Delete all points in the drawing



Points can be really annoying.
The following system variables control the visibility of points:
<dl>
	<dt>PDMODE</dt>
	<dd>Controls the type of point.  Common vaues:
		
			- 0 - A point
			- 1 - Nothing
			- 2 - A + sign
			- 3 - An X sign
		
	</dd>

	<dt>PDSIZE</dt>
	<dd>Controls the size of points.
	A positive number will make the point that many units large in modelspace,
	a negative number will maje the point that percentage of the current zoom.
	</dd>
</dl>


[[DelPoints Command|DelPoints]] will delete all points in the current space.
