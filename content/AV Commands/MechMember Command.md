---
type: AutoCADCommand
commandName: MechMember
blurb: Select and place a mechanical member in 3D
aliases:
  - MechMember
tags:
  - AutoCADCommand
cmdAliases: 
categories:
  - Mechanical
dwgtypes:
  - "[[AV-600 - Detail]]"
---
# MechMember
Select and place a mechanical member in 3D

---
## Procedure
- [[#Select and configure the specific member type you would like to use]]
- [[#Place the member into modelspace.]]
- Set the member's length.

---
### Select and configure the specific member type you would like to use
![[MechMember-Dialog.png|FloatRight]]Each member type uses a very similar dialog, with the member properties being the only difference across member type.

<span class=cmdDialog>Member Type</span>
>Select from the following member types:
>>- [[#Unistrut]]
>>- [[#HSS-Rect]]
>>- [[#HSS-Round]]
>>- [[#Angle Iron]]
>>- [[#C-Channel]]
>>- [[#I-Beam]]
>>- [[#Pipe]]
>Selecting a member type will change the dialog's properties section:

---
#### Unistrut
![[MechMember-Dialog-Unistrut.png|FloatRight]]<span class=cmdDialog>Product #</span>
>Select a specific Unistrut product number.

<span class=cmdDialog>Slot Type</span>
>Select a slot type, or None.  The slots will be cut into the bottom side of the unistrut member.

---
#### HSS-Rect
![[MechMember-Dialog-HSS-Rect.png|FloatRight]]<span class=cmdDialog>Rect HSS Properties</span>

<span class=cmdDialog>Height</span>
>Specify the height of the HSS.

<span class=cmdDialog>Width</span>
>Specify the width of the HSS.

<span class=cmdDialog>Thickness</span>
>Specify the thickness of the HSS material.	

---
#### HSS-Round
![[MechMember-Dialog-HSS-Round.png|FloatRight]]<span class=cmdDialog>Diameter</span>
>Specify the diameter of the HSS.

<span class=cmdDialog>Thickness</span>
>Specify the thickness of the HSS material.

---
#### Angle Iron
![[MechMember-Dialog-Angle.png|FloatRight]]<span class=cmdDialog>Height</span>
>Specify the height of the angle iron.

<span class=cmdDialog>Width</span>
>Specify the width of the angle iron.

<span class=cmdDialog>Thickness</span>
>Specify the thickness of the angle iron material.

---
#### C-Channel
![[MechMember-Dialog-Channel.png|FloatRight]]<span class=cmdDialog>Designation</span>
>Select the designation of the C-channel here.
<span class=floatClear></span>

---
#### I-Beam
![[MechMember-Dialog-Beam.png|FloatRight]]<span class=cmdDialog>Use Metric Designation</span>
>The designation is available in metric or imperial units.
>Select metric here.

<span class=cmdDialog>Designation</span>
>Select the designation of I-Beam here.

---
#### Pipe
![[MechMember-Dialog-Pipe.png|FloatRight]]<span class=cmdDialog>Size</span>
>Select the nominal pipe size.

<span class=cmdDialog>Schdule</span>
>Select the schedule (thickness) of the pipe.

---
### Apply Slice Settings
![[MechMember-Slice.png|FloatRight]]The <span class=cmdDialog>slice</span> section allows you to slice the ends of the created member at creation.

- The first point selected during placement will represent the center of the bottom end of the member.
- The opposite end of the member from the bottom will be the top.
- The selected edge (Up, Left, Right, Down), represents that you want the slice to be anchored on that edge, and cut into the member from there.
- The edges will rotate with the member, if the member is rotated.
- Provide an angle in <span class=cmdDialog>Slice Angle</span>.

---
### Apply a Rotation
<span class=cmdDialog>Member Rotation:</span>
If you want the member to be rotated at placement, you can provide a rotation angle here.
This will rotate the member longitudinally, along it's length.

---
### Place the member into modelspace
#todo Add more information here

---
## Related Commands
```dataview
TABLE WITHOUT ID
	link(file.link, commandName) AS " ", blurb as ""
FROM "AutoCAD Command Reference"
WHERE contains(categories, this.categories[0]) AND commandName != this.commandName
```

---
## Sample Output
![[MechMember-Results-Pipe.png|FloatRight]]
![[MechMember-Results-Beam.png|FloatRight]]
![[MechMember-Results-Channel.png|FloatRight]]
![[MechMember-Results-Angle.png|FloatRight]]
![[MechMember-Results-HSS-Round.png|FloatRight]]
![[MechMember-Results-HSS-Rect.png|FloatRight]]
![[MechMember-Results-Unistrut.png|FloatRight]]
