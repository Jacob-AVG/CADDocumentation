---
type: AutoCADCommand
commandName: LaySel
blurb: Get a key name for a specific layer
aliases:
  - LaySel
tags:
  - admin
  - unreviewed
cmdAliases: 
categories:
  - Admin
dwgtypes:
  - "[[Any Drawing]]"
---
# LaySel
Get a key name for a specific layer



Displays a list of all Aligned Vision Group layers and their key name, allowing the user to select a layer, and have it's key name stored in the windows clipboard, to be pasted into code somewhere.
![[LayerSelect.png|FloatLeft]]
All layers that may be used by the Aligned Vision Group AutoCAD system must be "known about" by the code.
Each layer has it's name, colour, linetype, plot-style, and other settings, along with a key name, stored in a specific AutoCAD dwg file.
