---
type: AutoCADCommand
commandName: ConduitFill
blurb: Choose cables to fill, and then label a conduit in a riser drawing
aliases:
  - ConduitFill
tags:
  - AutoCADCommand
cmdAliases:
  - CFill
categories: 
dwgtypes:
  - "[[AV-200 - Riser]]"
---
# ConduitFill
Choose cables to fill, and then label a conduit in a riser drawing.


>[!NOTE]
>This is the oldest version of this command, but the least dependent.
>
>This version of the command does not depend upon [[DeviceDefinitions having been set]] #todo explain this
>
>You might want to use the better command [[ConduitFillFromDev Command|ConduitFillFromDev]], or better yet, [[ConduitFillAmazing Command|ConduitFillAmazing]]

![[ConduitFill-Results.png|FloatRight]]
## Procedure
- Use [[#The ConduitFill Dialog]] to define a conduit label
	- Select cable types to go in the conduit.
	- Specify a label creation mode.
	- Specify a label placement offset, if applicable.
	- Specify a system, if applicable.
	- Specify what label contents to include.
	- Choose a conduit size.
- [[#Label Creation|Place conduit labels]]
## The ConduitFill Dialog
![[ConduitFill-Dialog.png|FloatRight]]

<span class=cmdDialog>Cable Types</span>
>Lists all available cable types.

<span class=cmdDialogButton>+</span> & <span class=cmdDialogButton>+ Plenum</span>
>Adds 1 of the currently selected cable type to the "Conduit Contents" list.

<span class=cmdDialog>Conduit Contents</span>
>Lists the contents of the current conduit.

<span class=cmdDialogButton>-</span>
>Remove 1 of the currently selected cable type from the "Conduit Contents" list.

<span class=cmdDialogButton>Clear</span>
>Empty the "Conduit Contents" list.

 <span class=cmdDialog>Label Creation</span>
>Specify what label direction you would like to use.
>"Side-Left" and "Side-Right" are for labelling vertical segments.
>"Above-Left", "Above-Right", "Below-Left", and "Below-Right" are for labelling horizontal segments.

<span class=cmdDialog>Label Placement</span>
>If the current "Label Creation" mode is "Above-" or "Below-", You have the option of placing the label by clicking where you want the ellipse to be, or clicking where the conduit meets the device, and this would offset a ways to make it look nice.

<span class=cmdDialog>System</span>
>It may be necessary to define conduits as belonging to "Systems", allowing the contractor who is pulling the cable to group cable by systems to reduce the number of conduits used. If you provide a system in the edit box, it will appear as part of the label.

<span class=cmdDialog>Label Contents</span>
>Specify what properties should be displayed with the conduit label. You can specify to show the conduit contents, the conduit size, or both. You can also include the fill ratio.
#todo Explain conduit maths

<span class=cmdDialog>Conduit Size</span>
>Once you are satisfied with the contents and settings, select your desired conduit size by clicking on the specific size button.
>As you add cables to the current conduit, the fill ratios will update next to the buttons, and buttons will become deactivated as they become too full.


---
## Label Creation
Upon selecting a conduit size, you will be sent back to the drawing, and presented with the prompt:
<span class=cmdPrompt>Specify where to place the label:</span>
Keep clicking to place the same conduit label.
