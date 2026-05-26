---
type: AutoCADCommand
commandName: SwapGear
blurb: Replace one or all of a functional block with another
aliases:
  - SwapGear
tags:
  - AutoCADCommand
  - unreviewed
cmdAliases: 
categories:
  - Gear
dwgtypes:
  - "[[AV-300 - Functional]]"
---
# SwapGear
Replace one or all of a functional block with another

---
## Use
While working in a functional drawing, you may want to replace a given piece of functional gear.
[[SwapGear Command|SwapGear]] allows you to replace one or all of a selected component with another functional component.


---
## Procedure
- [[SwapGear Command#Select the gear to be swapped|Select the gear to be swapped]]
- [[SwapGear Command#Select the gear to use in it's place|Select the gear to use in it's place]]
- [[SwapGear Command#Decide what to do with the other instances|Decide what to do with the other instances]]
			

---
### Select the gear to be swapped:
Select a piece of functional gear that you want to replace.
You may select a functional block or an accessory.

---
### Select the gear to use in it's place

![[PutGearFromPart.png]]

Select the new component from the gear selector dialog.
<span class=cmdDialog>Type</span>
	Choose between "Functional" and "Accessories".  
	See [[MakeGear Command|MakeGear]] for more info.

<span class=cmdDialog>Manufacturer</span>
	Select the component's manufacturer from this list.

<span class=cmdDialog>Model</span>
	Select the component's model from this list.

<span class=cmdDialogButton>Make Gear</span>
	In the [[PutGear Command|PutGear]] command, it is possible to switch to the [[MakeGear Command|MakeGear]] command by clicking this button.
	This option has been disabled when running [[SwapGear Command|SwapGear]].

<span class=cmdDialogButton>Put Gear</span>
	Accept the currently selected component, and proceed to the replacement stage.

<span class=cmdDialogButton>Cancel</span>
	Exit from the [[SwapGear Command|SwapGear]] command without replacing any components.

---
### Decide what to do with the other instances
![[SwapGearMarkingDialog.png]]
If your drawing contains more than 1 instance of the originally selected component, 
you will be presented with the marking dialog:


<span class=cmdDialog>Mark swapped gear</span>
	If this is checked, the new components will be enclosed within revision clouds on the layer "AVG_SwappedGearCheck".


<span class=cmdDialogButton>Selected Only</span>
	Only the single selected block will be replaced.


<span class=cmdDialogButton>All</span>
	All instances of the selected block will be replaced.


<span class=cmdDialogButton>Cancel</span>
	Exit from the [[SwapGear Command|SwapGear]] command without replacing any components.
