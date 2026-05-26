---
type: AutoCADCommand
commandName: LocFix
blurb: Correct sloppy placement/editing of a location box and it's text
aliases:
  - LocFix
tags:
  - AutoCADCommand
  - unreviewed
cmdAliases: 
categories:
  - Cleanup
  - Alignment
  - Locations
dwgtypes:
  - "[[AV-300 - Functional]]"
---
# LocFix
Correct sloppy placement/editing of a location box and it's text

Most [[Location Box|location box]] stretches occur horizontally.
After expanding and contracting the sides of a location box, the text will inevitably become off-center.
Fixing this is as simple as selecting the text and grip-editing to move it to the midpoint of the bottom line of the location box polyline.
I felt that was too much work, because I'm lazy.

## Procedure


<span class=cmdPrompt>Select a location box line to fix:</span>
>Select the polyline of the location box. The text will be automatically re-aligned to the midpoint of the bottom line of the polyline, and the text editing interface will appear, allowing you to make any additional changes to the label.
