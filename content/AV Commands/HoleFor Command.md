---
type: AutoCADCommand
commandName: HoleFor
blurb: Create a circle as a hole for a screw
aliases:
  - HoleFor
tags:
  - AutoCADCommand
cmdAliases: 
categories: 
dwgtypes:
  - "[[AV-500 - Panel]]"
  - "[[AV-600 - Detail]]"
---
# HoleFor
Create a circle as a hole for a screw

## Use
Eventually, you need to draw a hole, in 2D, usually on a panel, that represents a hole for a screw.
**HoleFor** to the rescue!

## Procedure

- [[#Select the screw type, and the hole type]]
- [[#Place the hole in your drawing]]

---
### Select the screw type, and the hole type
![[HoleForDialog.png|FloatRight]]<span class=cmdDialog>Hardware Units</span>
Select the hardware units, either Imperial, or Metric.

<span class=cmdDialog>Screw</span>
Select a screw from the popup list.

<span class=cmdDialog>Draw</span>
Select one of the "Use" checkboxes to specify the diameter of circle to draw.
You can select from the following:
- Screw - The actual screw diameter.
- Tap - Drill size for the tap.
- Close-Fit
- Free-Fit

<span class=cmdDialog>Hole Type</span>
Select the type of hole.

<span class=cmdDialog>Round</span>
The curve traced out by a point that moves so that its distance from a given point is constant.  It's a circle.

<span class=cmdDialog>Slot</span>
The hole will be a horizontal obround twice as wide as the round hole.

<span class=cmdDialog>Drawing Units</span>
You should make sure this matches your drawing's units.  The generated hole will be scaled as per this value.

---
### Place the hole in your drawing
Upon clicking <span class=cmdDialogButton>OK</span>, you will be presented with the prompt:
<span class=cmdPrompt>Specify center of the hole:</span> 

You can keep clicking to place as many holes as you need.




