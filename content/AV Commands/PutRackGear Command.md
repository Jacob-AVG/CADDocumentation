---
type: AutoCADCommand
commandName: PutRackGear
blurb: Place rack-mount gear into a rack drawing
aliases:
  - PutRackGear
tags:
  - AutoCADCommand
cmdAliases:
  - PRG
categories:
  - Rack
dwgtypes:
  - "[[AV-400 - Rack]]"
---
# PutRackGear
Place rack-mount gear into a rack drawing


## Procedure
Many different styles of rack-mount gear can be placed into a rack,
using the [[PutRackGear Command|PutRackGear]] command.
You will be presented with the PutRackGear dialog:

## The PutRackGear dialog
![[PutRackGear-Dialog.png|FloatRight]]<span class=cmdDialog>Placement Mode</span>
>Controls how rack gear is to be placed:
><span class=cmdDialog>Free</span>
>>No restrictions on placement, no options.
>
><span class=cmdDialog>Constrained</span>
>>Placement of rack gear is constrained to only empty rack positions where the selected component will fit.

<span class=cmdDialog>Accessories</span>
>There are a number of rack-mount accessories which may be used.
>
><span class=cmdDialog>Name</span>
>> Select the type of accessory, from the following:
>>- Aligned Vision Group Header
>>- Aligned Vision Group Header + D-Hole
>>- Drawer
>>- Blank
>>- Vented Blank
>>- Brush Panel
>
><span class=cmdDialog>RU</span>
>>Some accessories are available in multiple heights. If that is the case, this option will be available.
>
><span class=cmdDialogButton>PutGear</span>
>> Place the currently selected accessory into a rack drawing.

<span class=cmdDialog>Simple Gear</span>
>Most components can be represented as a simple, full rack width, arbitrary height rack block.
>
><span class=cmdDialog>Name</span>
>>The name provided here will be used as the central label in the created rack block.
>
><span class=cmdDialog>RU</span>
>>Set the component's height here.
>
><span class=cmdDialog>PutGear</span>
>>Place a piece of SimpleGear, as per the settings, into a rack drawing.

<span class=cmdDialog>Split Gear</span>
>Some components are only available in split-gear, where the component is less that a full rack-width wide.
><span class=cmdDialogButton>Put SplitGear</span>
>>Launch the Put SplitGear dialog.

---
## The Split Gear dialog
![[PutRackGear-SplitGear-Dialog.png|FloatRight]]If you clicked <span class=cmdDialogButton>Put SplitGear</span>, you will be presented with this dialog.

<span class=cmdDialog>Size</span>
Select the size of the individual component.

<span class=cmdDialog>Devices</span>
>Based on the size selection above, some number of device fields will be available for editing.
>Supply the name for each device.

<span class=cmdDialogButton>PutGear</span>
>Place a split gear block into a rack drawing.

<span class=cmdDialogButton>Cancel</span>
>Exit the dialog, return the the PutRackGear dialog.

---
<span class=cmdDialog>Gear from Functional Block</span>
>In the [[MakeGear Command|MakeGear]] dialog, during creation, you can set the component's RU height.  This value is used here.
>
><span class=cmdDialog>Manu</span>
>>Select a manufacturer.
>
><span class=cmdDialog>Model</span>
>>Select a model from the above manufacturer.
>
><span class=cmdDialogButton>Edit</span>
>>The selected component's RU height will be displayed above this button. Click this button to edit the selected component's RU height.  This will update it in the block definition.
>
><span class=cmdDialogButton>PutGear</span>
>>Place a piece of simpleGear, as per the selected component's settings, into a rack drawing.



<span class=cmdDialog>From Panel File</span>
>Allows you to extract complete panel config and engraving from a separate panel file.  Kinda works.  Save often.
>
><span class=cmdDialogButton>Select File</span>
>>Allows you to select a panel file, which will be scanned for panel definitions.
>
><span class=cmdDialog>Panel</span>
>>Displays a list of all panel definitions found in the selected panel file.
>
><span class=cmdDialogButton>PutGear</span>
>>Place the currently selected panel into a rack drawing.

<span class=cmdDialogButton>Cancel</span>
>Cancel from the dialog, don't place any rack gear.


![[PutRackGear-Results.png|FloatRight]]Upon accepting a specific type of gear, you will be asked to place it in modelspace.
Place the rack gear in the correct location in the rack.
The placed components (except for Accessories and Panels), will be created as a block with attributes.
The component labels may be changed after placement.

If you selected "Constrained" placement mode, you will be limited to only placing the gear in a legal rack position where the component will fit.

---
## Things you probably want to do with the rack drawing
- [[ChangeRackSettings Command|Change the settings]] of a placed rack
- [[RKPower Command|Create power distribution]] in the rack
- [[RackLister Command|List]] the gear in a rack

---
## Related Commands
```dataview
LIST FROM "AutoCAD Command Reference" where contains(categories, this.categories[0])
```