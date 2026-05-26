---
type: AutoCADCommand
commandName: ConduitFillFromDev
blurb: Get conduit info from device selection, then label conduits
aliases:
  - ConduitFillFromDev
tags:
  - AutoCADCommand
cmdAliases:
  - CFillFromDev
  - CFillDev
  - DevCFill
categories:
  - DevMan
dwgtypes:
  - "[[AV-200 - Riser]]"
---
# ConduitFillFromDev
Get conduit info from [[Device Block|device]] selection, then label conduits with a [[Conduit Label]] ^a7dd3e
>[!NOTE]
>This command requires that this drawing be part of a [[DeviceManager Command|DeviceManager]] project.

![[ConduitFill-Results.png|FloatRight]]
## Procedure
- Select a device type
- Specify a label creation mode.
- Specify a label placement offset, if applicable.
- Specify whether to use the system, if applicable.
- Specify what label contents to include.
- Place conduit labels.


### The Conduit Fill From Device Dialog
![[ConduitFillFromDev-Dialog.png|FloatRight]]Specify conduit settings

<span class=cmdDialog>Devices</span>
>Lists all devices as defined in [[DeviceManager Command|DeviceManager]].

<span class=cmdDialog>Conduit Info</span>
>List all the conduits for the selected device, as defined in [[DeviceManager Command|DeviceManager]].

<span class=cmdDialog>Label Creation</span>
>Specify what label direction you would like to use.
>"Side-Left" and "Side-Right" are for labelling vertical segments.
>"Above-Left", "Above-Right", "Below-Left", and "Below-Right" are for labelling horizontal segments.

<span class=cmdDialog>Label Placement</span>
>If the current "Label Creation" mode is "Above-" or "Below-", You have the option of placing the label by clicking where you want the ellipse to be,or clicking where the conduit meets the device, and this would offset a ways to make it look nice.

<span class=cmdDialog>Use System</span>
>It may be necessary to define conduits as belonging to "Systems", allowing the contractor who is pulling the cable to group cable by systems to reduce the number of conduits used.
>If the selected conduit for the selected device has a system defined for it, you can check this box and have it included in the label contents.

<span class=cmdDialog>Label Contents</span>
>Specify what properties should be displayed with the conduit label. You can specify to show the conduit contents, the conduit size, or both.
>You can also include the fill ratio.

<span class=cmdDialogButton>Place</span>
>Accepts the currently selected conduit and proceeds to label creation.


### Label Creation
Upon accepting a conduit size, you will be sent back to the drawing, and presented with the prompt:

<span class=cmdPrompt>Specify where to place the label or [Offset/Side/Level/End]&lt;End>:</span>
>Keep clicking to place the same conduit label, or use one of the options:

<span class=cmdPrompt>Side</span>
>Type <span class=keyboardKey>S</span> to toggle the label's side between Left and Right.

<span class=cmdPrompt>Level</span>
>Type <span class=keyboardKey>L</span> to cycle through the levels
>- Above
>- Side
>- Below



<span class=cmdPrompt>Offset/noOffset</span>
>Change the current offset setting, depending on the current level:

Below/Above
>Toggles between inserting the label at the ellipse, or offset from that.

Side
>Asks for an integer, this represents the conduit offset.



<span class=cmdPrompt>End</span>
>Type <span class=keyboardKey>E</span> for end, or <span class=keyboardKey>Cancel</span> or simply <span class=keyboardKey>Enter</span> to end conduit labeling.


## Things you probably want to do with the conduit labels

- [[ChangeConduitLabelSettings Command|Change]] the conduit label settings, to change the label contents.
- [[UpdateConduitLabels Command|Update]] the conduit label, based upon changes made within [[DeviceManager Command|DeviceManager]].
