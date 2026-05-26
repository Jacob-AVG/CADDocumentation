---
type: AutoCADCommand
commandName: PutSFP
blurb: Create an SFP module to be placed 'within' a cardframe
aliases:
tags:
  - AutoCADCommand
cmdAliases: 
categories:
  - Gear
dwgtypes:
  - "[[AV-300 - Functional]]"
---

# PutSFP Command
---
Create an SFP module to be placed 'within' a cardframe
![[SFPSelector Dialog.png]]
Select the desired SFP module in the list. If the one you want is not there, let Jacob know, and he'll let you know what needs to happen.

<span class=cmdDialog>Search</span>
> Type any value here, and the list of selectable modules will be filtered to only include those who match the search criteria

<span class=cmdDialogButton>OK</span>
> Proceed to placement. You are placing the SFP module as if it were equipment placed through `PutGear`. Alignment settings may impede your placement, be sure to disable `aLign` mode for easier placement.


SFP modules are blocks like equipment blocks. Unlike cardframe blocks, SFP module blocks may be freely copied through the drawing as needed without negatively affecting [[GearLister Command]] results