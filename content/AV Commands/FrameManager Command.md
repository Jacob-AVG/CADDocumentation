---
type: AutoCADCommand
commandName: FrameManager
blurb: Manage frames and their layouts
aliases: 
tags:
  - AutoCADCommand
cmdAliases:
  - FMan
categories:
  - Layout
dwgtypes:
  - "[[AV-300 - Functional]]"
---
# FrameManager
Manage frames and their layouts

## Procedure
[[FrameManager Command|FrameManager]] manages your functional frames and their associated paperspace layout.

### The FrameManager dialog
![[FrameManager-MainDialog.png|FloatRight]]

<span class=cmdDialog>Existing Frames</span>
>Displays a list of all functional frames, and their attribute information. You can select multiple items in this list to edit many at once.

<span class=cmdDialog>DWG #</span>, <span class=cmdDialog>Room Name</span>, <span class=cmdDialog>Room #</span>, <span class=cmdDialog>Dwg Type</span>
>These headers represent the similarly named attributes from the frame.

<span class=cmdDialog>Line 1</span>, <span class=cmdDialog>Line 2</span>, <span class=cmdDialog> Line 3</span>
>Represents the contents of the 3 override attributes. See [[#Text Override Attributes]] for more info.

<span class=cmdDialogButton>Add</span>
>Add a new frame to the list.  You will be given the choice of where you would like to add. The following options are available:
- To the right
	- Based on the frame currently selected in the listbox, the next frame will be placed to the right of the right-most frame in this row. The drawing number will be the same, but the suffix will be incremented.
- Upward
	- The next frame will be placed in the left-most position of a new row above the top-most row of frames. The drawing number will be incremented compared to the last row, and the suffix will be set to "a"/"A"

Upon making a choice about next frame placement, you will be presented with the [[#Frame Info Dialog]], with the info of whatever frame was selected inserted into the fields.



<span class=cmdDialogButton>Edit</span>
> Edit the info for the currently selected frames. You may have multiple frames selected in order to edit the info on all of them simultaneously. You will be presented with the [[#Frame Info Dialog]], with the selected frame's information inserted into the fields.


<span class=cmdDialogButton>OK</span>
>Accept the changes made in the dialog, add any new frames, and edit any frames, as per the changes made in the dialog.


<span class=cmdDialogButton>Cancel</span>
>Discard any changes made in the dialog, return to the drawing without affecting frames or layouts.


---
### Frame Info Dialog
![[FrameManager-FrameInfoDialog.png|FloatRight]]Displays information for a frame, allowing direct editing of the information.
If you had multiple frames selected when clicking <span class=cmdDialogButton>Edit</span>, you may notice that some fields have the red asterix next to them, meaning that the values for that attribute varied. Only fields that you edit will be affected in the selected frames.


<span class=cmdDialog>Standard Attributes</span>
>Contains the standard attributes from the selected frame(s).

<span class=cmdDialog>DWG #</span>
>Represents the drawing number of this frame.  This cannot be edited.

<span class=cmdDialog>Room Name</span>
>Represents the name of the room that this frame is for.

<span class=cmdDialog>Room #</span>
>Represents the room number for the room this frame is for.

<span class=cmdDialog>Dwg Type</span>
>Represents the drawing type for this frame.



## Text Override Attributes
<span class=cmdDialog>Overrides</span>
By default, the attributes will be combined in the following way:

- {{ROOMNAME}}
- \[{{ROOMNUM}}]
- {{DWGTYPE}} FUNCTIONAL DRAWING

But this may not be desirable in all situations.

The overrides allow you to specify specifically how you would like to see the information on the titleblock. Once you provide an override, all 3 overrides will be used instead of the default system. There are some tags you can use to copy the standard attribute information:

{{ROOMNAME}}
>This will produce the room name as provided in the standard attributes.

{{ROOMNUM}}
>This will produce the room number as provided in the standard attributes.


{{DWGTYPE}}
>This will produce the drawing type as provided in the standard attributes.


These tags can be combined in a single field to allow you to build strings in interesting ways:

{{ROOMNAME}} - \[{{ROOMNUM}}] becomes AV EQUIPMENT ROOM - \[1234]


It may be a good idea to select many or all frames in the list box, and assign the same override format to all of them. This will cause all of their titleblocks to follow the same format, but you only need to type the format once.



<span class=cmdDialogButton>OK</span>
Accept the changes made to the frame(s) info, return to the [[#The FrameManager dialog]].


<span class=cmdDialogButton>Cancel</span>
Discard any changes made, return to the [[#The FrameManager dialog]].
