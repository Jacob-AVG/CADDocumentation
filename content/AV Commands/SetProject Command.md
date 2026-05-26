---
type: AutoCADCommand
commandName: SetProject
blurb: Set project information for this drawing, or push it into others.
aliases:
  - SetProject
tags:
  - AutoCADCommand
cmdAliases:
  - SETP
categories:
  - Project
dwgtypes:
 - "[[Any Drawing]]"
---
# SetProject
Set project information for this drawing, or push it into others.

## Use
It can be very useful to store project information in the drawing.
This information can be shared between drawings, and used within other commands.

- Set the project information in the [[#The SetProject dialog|SetProject dialog]], which will update the titleblocks.
- Use the project information in {{headerLink(text:other commands|id:setpothercmds

## Procedure
- Gather the proper project information.
- Use **SetProject** to set the information in the [[AV-000 - General|AV-000 drawing]].
- Open each individual drawing file, and use **SetProject** to inherit from the AV-000 drawing.

### The SetProject Dialog
![[SetProject-Dialog.png|FloatRight]]Project information is set and edited in the SetProject dialog:

<span class=cmdDialog>Project Line 1</span>,<span class=cmdDialog>Project Line 2</span>,<span class=cmdDialog>Project Line 3</span>
Supply a name for the project.
The name may span up to 3 lines on the titleblock. The project name must be in all caps.

<span class=cmdDialog>Job Number</span>
Supply the project's job number.
This should match Aligned Vision Group's internal job number.

<span class=cmdDialog>Drawn By</span>
Put your initials here.

<span class=cmdDialogButton>Revert</span>
Resets the contents of the dialog to the state at dialog startup.

<span class=cmdDialogButton>Inherit from AV-000.dwg</span>
Click this button, and the **SetProject** information from the local AV-000 drawing file will be copied into the current file.
If you are in an AV-000 drawing, or if no AV-000 drawing file exists in the current drawing's folder, this option will be disabled.

<span class=cmdDialogButton>Inherit from another drawing</span>
Click this button, and select another drawing file, and its **SetProject** information will be copied into the current file.

<span class=cmdDialogButton>Accept</span>
Accept any changes made to the project information, store the info in the current drawing, and update the titleblocks in the current drawing.

<span class=cmdDialogButton>Cancel</span>
Discard any changes made to the project information, and return to the drawing.


