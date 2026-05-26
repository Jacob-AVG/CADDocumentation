---
type: AutoCADCommand
commandName: EditLayerKeys
blurb: Edit the specific keys for layers, or add a new layer
aliases: [EditLayerKeys]
tags: [admin, unreviewed]
cmdAliases:
categories: [Admin]
dwgtypes: 
  - "[[Any Drawing]]"
---
# EditLayerKeys
Edit the specific keys for layers, or add a new layer



Displays a list of all Aligned Vision Group layers and their key name, allowing the user to select a layer and change it's key name.
![[LayerSelect.png|FloatLeft]]
All layers that may be used by the Aligned Vision Group AutoCAD system must be "known about" by the code.
Each layer has it's name, colour, linetype, plot-style, and other settings, along with a key name, stored in a specific AutoCAD dwg file.
