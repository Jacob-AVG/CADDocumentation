---
type: AutoCADCommand
commandName: MakeRack
blurb: Select and place a rack block for rack elevation drawing
aliases:
  - MakeRack
tags:
  - AutoCADCommand
cmdAliases: 
categories:
  - Rack
dwgtypes:
  - "[[AV-400 - Rack]]"
---
# MakeRack
Select and place a rack block for rack elevation drawing

---
## Procedure
- [[#Specify a rack name and select a rack]]
- [[#Set the rack's settings and labels]]
- [[#Place the rack in modelspace]]
---
### Specify a rack name and select a rack
![[MakeRack-Dialog.png|FloatRight]]Set a unique name for the rack, and select the rack style, height, and depth,
using the Rack Selector dialog.

<span class=cmdDialog>Name</span>
>Specify a name for the rack.
>[[Block Names Must Be Unique|This must be unique among all block names in the current drawing]].

<span class=cmdDialog>Rack</span>
>Select the specific rack, setting it's <span class=cmdDialog>Style</span>, <span class=cmdDialog>Height</span> and <span class=cmdDialog>Depth</span>

<span class=cmdDialogButton>OK</span>
> Accept the current settings, and move on to the rack settings dialog

---
### Set the rack's settings and labels
![[ChangeRackSettings - Dialog.png|FloatRight]]Set the visibility settings for the specific rack you are creating

<span class=cmdDialog>Labels Above Racks</span>
> Select from the following pieces of information to create as labels above the rack:
> - The rack block's name
> - The rack's product name from Middle Atlantic
> - The rack's height in RU spaces 
			
<span class=cmdDialog>RUGuides</span>
>Guide lines can be created along with the rack block to facilitate placement of gear.
>The lines can also be labelled with the RU position.

<span class=cmdDialog>Show</span> 
> will create the objects on a non-plot layer.

<span class=cmdDialog>Plot</span>
> will create the objects on a plotting layer.

<span class=cmdDialog>Opening Direction</span>
> Some racks are hinged, their opening direction can be set here.

<span class=cmdDialog>Labels Below Rack</span>
> Select from the following pieces of information to create as labels below the rack:
> - The rack block's name
> - The rack's product name from Middle Atlantic
> - The rack's height
			
<span class=cmdDialog>Plinth</span>
>You may want to have a plinth beneath your rack.  Specify that here.
>
><span class=cmdDialog>Use Plinth</span>
>>Checking this box toggles the use of a plinth on the current rack.
>
><span class=cmdDialog>Height</span>
>>Select the desired plinth height.  The value is in Inches.

<span class=cmdDialog>Person</span>
>Check this box to include a 2D person in elevation to the left of the rack.
		
<span class=cmdDialog>Rear Mounting</span>
>Check this box to enable rear mounting in this rack.  
>If rear mounting is active, the rack will be drawn with an additional "Rear Mounting" section, and [[constrained rack gear placement]] will use the rear RU positions as legal options.

---
### Place the rack in modelspace
![[MakeRack-Results.png|FloatRight]]
Place the rack in modelspace.
Upon placing the rack, it will have it's details added to it,
as per your settings in the previous dialog.

---
## Things you probably want to do with the rack drawing
- [[PutRackGear Command|Put gear]] into the rack
- [[ChangeRackSettings Command|Change the settings]] of a placed rack
- [[RKPower Command|Create power distribution]] in the rack
- [[RackLister Command|List]] the gear in a rack

---
## Related Commands
```dataview
LIST FROM "AutoCAD Command Reference" where contains(categories, this.categories[0])
```

