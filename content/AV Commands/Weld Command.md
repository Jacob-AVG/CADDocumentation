---
type: AutoCADCommand
commandName: Weld
blurb: Create a welding symbol
aliases:
  - Weld
tags:
  - AutoCADCommand
cmdAliases: 
categories:
  - Fabrication
dwgtypes:
  - "[[AV-600 - Detail]]"
---
# Weld
Create a welding symbol

---
## Procedure
- [[#Define some Weld properties in the weld dialog]]
- [[#Draw a leader and place the weld symbol in space]]

---
### Define some Weld properties in the weld dialog
![[Weld-Dialog.png|FloatRight]]<span class=cmdDialog>Near Side</span> & <span class=cmdDialog>Far Side</span>
>Used to define the properties for separate weld information for the near and far side of some component.

<span class=cmdDialog>Weld Type</span>
>Specify the weld type, from the following list:
>- Back or Backing
>- Bevel
>- Fillet
>- Flange-Corner
>- Flange-Edge
>- Flare-Bevel
>- Flare-V
>- J
>- Plug or Spot
>- Seam
>- Spot or Projection
>- Square
>- Surfacing
>- U
>- V
>
>The selection made here will be the basic weld symbol created.

<span class=cmdDialog>Weld Size</span>
>Specify the desired weld size. The value entered here will be placed to the left of the basic weld symbol.

<span class=cmdDialog>Effective Throat (E)</span>
>Specify the desired throat dimension. Parentheses will be added automatically, and these values will be placed between the weld size and the basic weld symbol.

<span class=cmdDialog>Length-Pitch</span>
>Specify the desired length and/or pitch of the weld. If both length and pitch are provided, be sure to separate values with a "-". The values entered here will be placed to the right of the basic weld symbol.>

<span class=cmdDialog>Groove/C-Sink Angle (deg)</span>
>Specify the angle for groove or plug welds, in degrees. The degree symbol will be added automatically. The values entered here will be placed directly above or below the basic weld symbol.

<span class=cmdDialog>Spot/Proj. Quantity(N)</span>
>Specify the desired number of spot or projection welds required. Parentheses will be added automatically, and these values will be placed directly above or below the basic weld symbol.

<span class=cmdDialog>Root Opening or Depth</span>
>Specify the desired root opening or the depth for the goove, plug, or slot welds. The values entered here will be placed above the weld size values.

<span class=cmdDialog>Finish Symbol</span>
>Specify the finish type, from the following list:
> - \- None \-
> - Chipping
> - Grinding
> - Hammering
> - Machining
> - Rolling
> - Unspecified
>
>Finish Symbol is only available if you have selected a Contour Symbol. The Finish symbol will be placed directly below or above the Contour symbol.

<span class=cmdDialog>Contour</span>
>Specify the Contour type, from the following list:
>- \- None \-
>- Flush
>- Concave
>- Convex
>
>Contour is not available for all weld types. The selected contour symbol will be placed directly below or above the basic weld symbol, or the groove angle values.


<span class=cmdDialog>Supplementary Symbols</span>
>Symbols that apply to the whole weld symbol, not just one side.

<span class=cmdDialog>Melt Through</span>
>Check this box if the weld is required to melt through the material. This parameter is only available if only one side has a weld type assigned. The Melt Through symbol will be added to the opposite side of the basic weld symbol.

<span class=cmdDialog>Stagger</span>
>Check this box is staggered welds are desired. This parameter is only available if both sides have a weld type assigned, and is not available for certain types of weld. This parameter causes the basic weld symbols to be offset from each other.


<span class=cmdDialog>Weld All Around</span>
>Check this box when a weld all around operation is required. This parameter is not available for certain types of weld. This parameter places a weld all around symbol (circle) at the end point of the reference line.


<span class=cmdDialog>Field Weld</span>
>Check this box when field weld operations are required. This parameter places a field weld symbol (flag) at the end point of the reference line. The flag will always point toward the tail.


<span class=cmdDialog>Tail</span>
>Check this box when a tail is required on the completed weld symbol. "TYP" will be inserted as the default notation.  This will be an editable attribute in the block.

<span class=cmdDialog>Use weld layer</span>
>If this is checked, the weld symbol will be placed on the layer "AVG_Dims_Welding". Otherwise, the weld symbol will be placed on the current layer.

<span class=cmdDialog>OK</span>
>Accept the weld settings, and place a weld symbol into space. A Weld Type must be specified for at least one side in order to be able to continue.

<span class=cmdDialog>Cancel</span>
>Exit the command, place no weld symbols.

<span class=cmdDialog>Help</span>
>Displays a small dialog, containing some helpful information about the weld symbol tool.



---
### Draw a leader and place the weld symbol in space
![[Weld-Results.png|FloatRight]]

<span class=cmdPrompt>Start point:</span>
>Select a starting point.  This will be the end point of the leader. The arrow points and lands here.

<span class=cmdPrompt>Specify next point or [End/Undo]&lt;End>: </span>
>Keep selecting points to draw out a leader line.

<span class=cmdPrompt>Undo</span>
>Undo the previous point selection. Remove the last point from the leader line, and redraw it.

<span class=cmdPrompt>End</span>
>End leader point selection. The weld symbol block will be placed at the last point on the leader.

>Pressing <span class=keyboardKey>Enter</span> will also cause this.



---
## Use
Placed weld symbols may be moved, copied, etc, as needed.
The leader points may be moved around.
Many of the properties are available to be edited as attributes of the weld symbol block.
All weld properties may be changed using [[ChangeWeld Command|ChangeWeld]]
