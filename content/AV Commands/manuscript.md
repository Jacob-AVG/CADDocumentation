# 1 Command


# 1
Detl1 layer control

---
## Use
It is often useful to be able to quickly and easily change the current layer, or the layer of selected objects.
1 activates the layer "Detail - 1", a red detailing layer.

---
## Procedure	
Immediately upon running this command, your current layer will be set to "Detail - 1".
If you have objects selected when you start the command, those objects will also be sent to the "Detail - 1" layer.

---
## Related Commands
```dataview
TABLE WITHOUT ID
	link(file.link, commandName) AS " ", blurb as ""
FROM "AutoCAD Command Reference"
WHERE contains(categories, this.categories[0]) AND commandName != this.commandName
```

---

# 11x17 Command


# 11x17

Meant to quickly print the current view to 11x17 on the most convenient printer for the user.  Worked at OldCo but has not been made to operate since moving.

---
## Related Commands
```dataview
TABLE WITHOUT ID
	link(file.link, commandName) AS " ", blurb as ""
FROM "AutoCAD Command Reference"
WHERE contains(categories, this.categories[0]) AND commandName != this.commandName
```




---

# 2 Command


# 2
Detl2 layer control

---
## Use
It is often useful to be able to quickly and easily change the current layer, or the layer of selected objects.
2 activates the layer "Detail - 2", a yellow detailing layer.

---
## Procedure	
Immediately upon running this command, your current layer will be set to "Detail - 2".
If you have objects selected when you start the command, those objects will also be sent to the "Detail - 2" layer.

---
## Related Commands
```dataview
LIST FROM "AutoCAD Command Reference" where contains(categories, this.categories[0])
```

---

# 252 Command


# 252
Change the selected object's layer to colour 252

---
## Use
You may want to change a layer's colour to 252, a light grey.

---
## Procedure
Upon launching 252, you will be asked to select objects whose layer's colour you want changed to 252.
If there is an active selection when the command is launched, it will be used instead of asking for a new selection.

Regardless of how the selection is obtained, each selected object's layer's colour will be changed to 252

---
## Related Commands
```dataview
LIST FROM "AutoCAD Command Reference" where contains(categories, this.categories[0])
```

---

# 3 Command


# 3
Detl3 layer control

---
## Use
It is often useful to be able to quickly and easily change the current layer, or the layer of selected objects.
3 activates the layer "Detail - 3", a green detailing layer.

---
## Procedure	
Immediately upon running this command, your current layer will be set to "Detail - 3".
If you have objects selected when you start the command, those objects will also be sent to the "Detail - 3" layer.

---
## Related Commands
```dataview
LIST FROM "AutoCAD Command Reference" where contains(categories, this.categories[0])
```

---

# 4 Command


# 4
Detl4 layer control

---
## Use
It is often useful to be able to quickly and easily change the current layer, or the layer of selected objects.
4 activates the layer "Detail - 4", a cyan detailing layer.

---
## Procedure	
Immediately upon running this command, your current layer will be set to "Detail - 4".
If you have objects selected when you start the command, those objects will also be sent to the "Detail - 4" layer.

---
## Related Commands
```dataview
LIST 
FROM "AutoCAD Command Reference" 
WHERE contains(categories, this.categories[0]) AND file.name != this.file.name
```




---

# 5 Command


s# 5
Detl5 layer control

---
## Use
It is often useful to be able to quickly and easily change the current layer, or the layer of selected objects.
5 activates the layer "Detail - 5", a blue detailing layer.

---
## Procedure	
Immediately upon running this command, your current layer will be set to "Detail - 5".
If you have objects selected when you start the command, those objects will also be sent to the "Detail - 5" layer.

---
## Related Commands
```dataview
LIST FROM "AutoCAD Command Reference" where contains(categories, this.categories[0])
```

---

# 6 Command


# 6
Detl6 layer control

---
## Use
It is often useful to be able to quickly and easily change the current layer, or the layer of selected objects.
6 activates the layer "Detail - 6", a magenta detailing layer.

---
## Procedure
Immediately upon running this command, your current layer will be set to "Detail - 6".
If you have objects selected when you start the command, those objects will also be sent to the "Detail - 6" layer.

---
## Related Commands
```dataview
LIST FROM "AutoCAD Command Reference" where contains(categories, this.categories[0])
```

---

# 7 Command


# 7
Detl7 layer control

---
## Use
It is often useful to be able to quickly and easily change the current layer, or the layer of selected objects.
7 activates the layer "Detail - 7", a white/black detailing layer.

---
## Procedure
Immediately upon running this command, your current layer will be set to "Detail - 7".
If you have objects selected when you start the command, those objects will also be sent to the "Detail - 7" layer.

---
## Related Commands
```dataview
LIST FROM "AutoCAD Command Reference" where contains(categories, this.categories[0])
```

---

# 8 Command


# 8
Detl8 layer control

---
## Use
It is often useful to be able to quickly and easily change the current layer, or the layer of selected objects.
8 activates the layer "Detail - 8", a grey detailing layer.

---
## Procedure	
Immediately upon running this command, your current layer will be set to "Detail - 8".
If you have objects selected when you start the command, those objects will also be sent to the "Detail - 8" layer.

---
## Related Commands
```dataview
LIST FROM "AutoCAD Command Reference" where contains(categories, this.categories[0])
```


---

# AA Command


# AA
Alert layer control

---
## Use
It is often useful to be able to quickly and easily change the current layer, or the layer of selected objects.
AA activates the layer "AV_Alert", a yellow notation layer.

---
## Procedure
Immediately upon running this command, your current layer will be set to "AV_Alert".
If you have objects selected when you start the command, those objects will also be sent to the "AV_Alert" layer.

---
## Related Commands
```dataview
LIST FROM "AutoCAD Command Reference" where contains(categories, this.categories[0])
```

---

# AccessorizeRack Command


# AccessorizeRack
Add accessories to a rack - Not exactly working

---
## Use
Allows you to add accessories to a rack.

---
## Procedure
This command really doesn't work, but if it did, it would do the following:
-  Select a rack block created using MakeRack
	- A dialog would appear, giving you choices about the types of accessories might make sense to add to the selected rack.
	- You would select the desired accessory types, assign any necessary options, and add the accesory to the rack.
	- Placed accessories would be shown either graphically, or just with a leader and some text.
	- RackLister would be able to extract the accessories from the rack.

---
## Related Commands
```dataview
LIST FROM "AutoCAD Command Reference" where contains(categories, this.categories[0])
```

---

# AddCustomConnector Command

p---
type: AutoCADCommand
commandName: AddCustomConnector
blurb: Add a custom connector to a box panel
aliases:
  - AddCustomConnector
tags:
  - AutoCADCommand
  - unreviewed
cmdAliases: 
categories:
  - Panel
  - Detail
dwgtypes:
  - "AV-500 - Panel"
---
# AddCustomConnector
Add a custom connector to a box panel



{{note(text:All panel commands must be run from a drawing started from the "AVG PANEL MAKER.dwt" file.)}}


Connectors can be added to box style panels.
## Procedure

	<dl>
		<dt><span class=cmdPrompt>Select the panel to which you'd like to add a connector:</span></dt>
		<dd>Select a box panel to which you would like to add a connector.</dd>

		<dt>Select a connector type</dt>
		<dd>![[AddCustomConnector-Dialog.png|FloatRight]]
			Select the specific connector type to add.
			</dd>
			
		<dt><span class=cmdPrompt>Specify the center of the connector::</span></dt>
		<dd>Specify a location for the connector.
		This point represents the new insertion point for the connector and cutout blocks.
		This will almost always be the center of the hole.
		</dd>
	</dl>





## Things you probably want to do with the panel

	- Configure the connectors on the panel
	- Rotate the panel (custom box panels only)
	- Move connectors on the panel (custom box panels only)
	- Rotate connectors on the panel (custom box panels only)
	- Delete connectors from the panel (custom box panels only)
	- Clone the panel to create a duplicate
	- Rename the panel
	- Label the panel
	- Label connectors on the panel
	- Create links between connectors
	- Delete all engraving from the panel
	- Prep the panel for engraving


---

# AddLayer Command


# AddLayer
Add a currently frozen or off layer to the visible set


---
## Use
It is only a matter of time before you find yourself wanting to see something on a hidden layer, but you don't remember the name of the layer.
AddLayer allows you to select objects from hidden layers in order to have those layers made visible.

---
## Procedure
Upon launching AddLayer, all frozen and off layers will be shown.
Select the objects whose layers you want made visible, and press <span class=keyboardKey>Enter</span>.
The selected objects' layers will be made visible.

---
## Related Commands
```dataview
TABLE WITHOUT ID
	link(file.link, commandName) AS " ", blurb as ""
FROM "AutoCAD Command Reference"
WHERE contains(categories, this.categories[0]) AND commandName != this.commandName
```


---

# AddQuantityAttrib Command


# AddQuantityAttrib
`= this.blurb `



More documentation of the AddQuantityAttrib Command


---

# AddQuantityAttribToAllBlocks Command


# AddQuantityAttribToAllBlocks
`= this.blurb `



More documentation of the AddQuantityAttribToAllBlocks Command


---

# AddRevNote Command


# AddRevNote
`= this.blurb `



More documentation of the AddRevNote Command


---

# AdornFuncFrame Command


# AdornFuncFrame
`= this.blurb `



More documentation of the AdornFuncFrame Command


---

# AlertBox Command


# AlertBox
`= this.blurb `



More documentation of the AlertBox Command


---

# All0 Command


# All0
Set everything to the zero layer



## Use
		It may be desirable to put ALL objects in the current drawing on the layer "0".
		This is usually only desired in block drawings.
		
		{{note(text:This command will literally move EVERYTHING in the current drawing to the "0" layer.
		All layers will be thawed and unlocked, so even if there were non-visible objects, they will ALL be moved.
		If you don't want to affect everything, and you likely don't, you probably want BlockDestroyer.)}}



## Procedure
		Upon launching All0, the following steps will be performed:
		
			- Turn on all layers
			- Thaw all layers
			- Unlock all layers
			- For each block definition in the drawing (this includes ModelSpace),
				
					- For each object in the block definition,
						
							- Put the object on the layer "0".
						
					
				
			
		


---

# AutoTexter Command


# AutoTexter
Auto-Incrementing text relabeller
## Procedure
- Define settings in the dialog
- #Select text entities to apply labels to

---
## The AutoTexter Dialog
![[AutoTexter-Dialog.png|FloatRight]]<dl>
		<dt><span class=cmdDialog>Prefix:</span></dt>
		<dd>Supply a constant prefix.
		This prefix will be used at the beginning of all affected text entities.</dd>

		<dt><span class=cmdDialog>Suffix:</span></dt>
		<dd>Supply a constant suffix.
		This suffix will be used at the end of all affected text entities.</dd>
		
		<dt><span class=cmdDialog>Add Spaces</span></dt>
		<dd>Check this box to add spaces between the prefix, number, and suffix.</dd>

		<dt><span class=cmdDialog>Preview</span></dt>
		<dd>A preview of the first composed string will be displayed here, for preview purposes.</dd>

		<dt><span class=cmdDialog>Increment:</span></dt>
		<dd>Supply an amount by which the numerical component will be incremented at each step.
		The default value is 1, but you may provide any integer, even negative numbers.</dd>

		<dt><span class=cmdDialogButton>OK</span></dt>
		<dd>Upon accepting the current settings, you will proceed to the labelling stage.</dd>

	</dl>


## Select text entities to apply labels to

Select text entities in the order that you want, in order to incrementally label them according to the settings from the dialog.

### Elements that you may select during AutoTexter:
- Text in the current space
- MText in the current space
- Attributes of blocks in the current space
- Panel label text created using PCLabel

---
## Related Commands
```dataview
TABLE WITHOUT ID
	link(file.link, commandName) AS " ", blurb as ""
FROM "AutoCAD Command Reference"
WHERE contains(categories, this.categories[0]) AND commandName != this.commandName
```


---

# Awesome Command


# Awesome





---

# BlackBackground Command



# BlackBackground
Make the background of AutoCAD black


---
## Related Commands
```dataview
TABLE WITHOUT ID
	link(file.link, commandName) AS " ", blurb as ""
FROM "AutoCAD Command Reference"
WHERE contains(categories, this.categories[0]) AND commandName != this.commandName
```



---

# BlockCleaner Command


# BlockCleaner
`= this.blurb `

---
## Use
Poorly constructed blocks can cause problems;
unnecessary layering, points, bad linetypes, etc. ^19c90c

BlockCleaner can clean up a lot of problems with blocks.

>[!NOTE]
>You shouldn't ever need to run BlockCleaner on blocks created from the Aligned Vision Group AutoCAD system.  This tool is meant to clean up other people's blocks.


---
#todo replace this image with blockcleaner's
## Procedure
![[BlockDestroyer-Dialog.png|FloatRight]]Select one or more blocks to be cleaned.  A dialog will be displayed.
You are able to delete the following elements from the block definition:
- Attributes
- Text
- Points

You are able to make the following modifications to the objects in the block definition
- Set the object's layer to "0"
- Set the object's colour, linetype, lineweight, etc to "ByLayer"
- Set the object's linetype scale to 0

<span class=cmdDialog>Recurse on blocks</span>
When this is checked,
all blocks found within the selected block will also be destroyed with the same settings.


---

# BoltPutter Command


# BoltPutter
Select some hardware, create and place the hardware

---
## Procedure
- #Select and configure a bolt in the Bolt Selector dialog
- #Place the bolt in modelspace

---
### Select and configure a bolt in the Bolt Selector dialog
![[BoltPutter-Dialog.png|FloatRight]] <span class=cmdDialog>Hardware Type:</span>
>Select the bolt or hardware type. The Size, Length, and Include options will update based upon your selection.
>Select from the following:
>>- Grade-8 Hex
>>- Hex Socket Cap
>>- Button Head
>>- Flat Head
>>- Eye Bolt
>>- Threaded Rod

<span class=cmdDialog>Size:</span>
>Select the desired size of hardware. This represents the radius of the shaft.

<span class=cmdDialog>Length:</span>
>Select the desired length of hardware. Your hardware must be long enough to go through the material, plus any used washers and nuts.
>Size and Length are tied together in "Eye Bolt" mode.
>Length is defined by Material Thickness in "Threaded Rod" mode.


#### Other Hardware
You can select which individual components to include at insertion.  Some hardware types will not allow use of other hardware

<span class=cmdDialog>Include Bolt</span>
>Check this box to include the bolt during insertion.
>In "Threaded Rod" mode, this changes to <span class=cmdDialog>Include Front Nut</span>.

<span class=cmdDialog>Include Front Washer</span>
>Check this box to include a washer in front(same side as bolt head). Not available in "Hex Socket Cap", "Button Head", or "Flat Head" mode.

<span class=cmdDialog>Include Back Washer</span>
>Check this box to include a washer in the back(same side as nut). Not available in "Hex Socket Cap", "Button Head", or "Flat Head" mode.

<span class=cmdDialog>Include Nut</span>
>Check this box to include a nut in the back. In <span class=cmdDialog>Threaded Rod</span> mode, this changes to <span class=cmdDialog>Include Back Nut</span>.

#### Material Information
<span class=cmdDialog>Min Thickness:</span>
>Given the currently selected hardware, and the current Include settings, this reports the minimum material thickness in which the current bolt can be used. Flat-head bolts are countersunk into the material, so they cause this value to be non-zero.

<span class=cmdDialog>Max Thickness:</span>
>Given the currently selected hardware, and the current Include settings, this reports the maximum material thickness which can be traversed with the current bolt.

<span class=cmdDialog>Material Thickness:</span>
>Provide a material thickness here. This would represent the distance between the opposite faces of the materials being bolted together. 
>If this value exceeds the "Max Thickness", you will be unable to place the bolt.
>Upon placement, the placed components will have this distance between the front and back.

<span class=cmdDialogButton>Get Thickness</span>
>Clicking this button will allow you to specify a distance in modelspace. The specified distance will be used in the "Material Thickness" field.

<span class=cmdDialogButton>OK</span>
If the current "Material Thickness" is greater than "Min Thickness", and less than "Max Thickness", you will be presented with the option of placing the selected bolt, and all accompanying components, into modelspace.

<span class=cmdDialogButton>Cancel</span>
>Exit the dialog, place no bolt.

---
## Place the bolt in modelspace
![[BoltPutter-Results.png|FloatRight]]

<span class=cmdPrompt>Specify a base point for the bolt (and everything else):</span>
>Specify a base point for the bolt.
>The point you are selecting is the point where the center of the shaft of the bolt intersects with the material. This is either the bottom surface of the bolt head, or the bottom of the front washer, if placed.
>Upon selecting a point, the bolt, washers, and nut will be placed in the correct location, if included.

<span class=cmdPrompt>Select objects to delete holes from or &lt;None&gt;:</span>
>If the placed bolt interferes with any existing 3d solids, you will be presented with the prompt above.
>Select any 3d solids through which you would like to cut the holes necessary for the placed bolt,	or press <span class=keyboardKey>Enter</span> to select None.

---
## Related Commands
```dataview
TABLE WITHOUT ID
	link(file.link, commandName) AS "", blurb as ""
FROM "AutoCAD Command Reference"
WHERE contains(categories, this.categories[0]) AND commandName != this.commandName
```


---

# BracketLabel Command


# BracketLabel
Create a bracket-style label across a number of objects


## Procedure
![[BracketLabel.png|FloatRight]]

- #Select Some Points for the Bracket
- #Select a Label Location
- #Provide a Label

## Select Some Points for the Bracket
<span class=cmdPrompt>Bracket Label - First point:</span>
>Select a point

<span class=cmdPrompt>Bracket Label - Second point:</span>
>Select a second point, either horizontally or vertically aligned with the first.

## Select a Label Location
![[BracketLabel-Direct-Vert.png|FloatLeft]]![[BracketLabel-Direct-Horz.png|FloatRight]]




Select a label direction, either above or below a horizontal bracket, or to the left or right of a vertical bracket.

## Provide a Label
Once the label has been placed, the text editor interface will be activated, and you can provide the label.


---

# BubbleFix Command


# BubbleFix
Fix moved bubbles, and mark ones that have more or less than 2



If bubbles are moved from one functional frame to another,
The drawing number reference in the lower half of the bubbles will no longer be correct.
This can be a pain in the ass to fix manually, because remembering things, and editing attributes is "hard".
Run BubbleFix, and all bubbles in the drawing will be analyzed, and broken into 3 groups:
	<dl>
	
		<dt>Properly linked Bubble Pairs</dt>
		<dd>Bubbles which have exactly 1 sibling.</dd>
		<dd>Bubble pairs will have their drawing references checked, and corrected if necessary.</dd>
		<dd>If one of these bubbles if found outside of a frame, it will be marked with a revcloud.</dd>

		<dt>"Lonely" Bubbles</dt>
		<dd>Bubbles which don't have a sibling.</dd>
		<dd>They will be marked with a revcloud.</dd>

		<dt>"Crowded" Bubbles</dt>
		<dd>Bubbles which have more than 1 sibling, because 3's a crowd.</dd>
		<dd>They will be linked with a Link polyline.
		You will need to delete one of these.</dd>

	</dl>


---

# BubbleLabel Command


# BubbleLabel
Create labels at bubbles




## Use
It can be very helpful to label bubbles, 
indicating the destination of the cables traversing the bubble pair.
This label is not meant as an individual cable label, for that you should use SDLabels.
This label is meant to refer to all the cables traversing the bubble pair.		

---
## Procedure
![[BubbleLabel.png|FloatRight]]

- #Select one or more bubbles
- #Select the side on which you'd like the label
- #Provide the label text

---
### Select one or more bubbles			
<span class=cmdPrompt>Select the bubble(s) to label:</span>
<span class=cmdPrompt>Select objects</span> - Select one or more existing bubble blocks.
You are about to create a single label object, so if you are selecting multiple bubbles, they should be pretty close together. If you select multiple bubbles, the label will be placed vertically centered among the bubbles.  You should probably only select up to 2 bubbles, as with 3, it's unclear if any but the middle bubble are labelled.

---
### Select the side on which you'd like the label
![[BubbleLabelSide.png|FloatRight]]If you select a bubble which has cables hitting it, this step will be skipped, because obviously the label goes on the side opposite the cables. If you select a bubble which has no cables hitting it, you must specify what side the label will go on.


---
### Provide the label text
An MText entity will be created, and you will be presented with the MText editor activated on the text.
Provide the label, and any formatting that you want.


The created label is a simple MText entity, and can be handled as such.


---

# Bubbler Command


# Bubbler
Place reference bubbles in pairs

---
## Use
Sometimes, on the smallest of jobs, the entirety of a system drawing fits on a single page.
On larger jobs, however, it is inevitable that components which need to be connected will be placed on different pages.
In order to connect these components, there must be some means of routing cables from one drawing to another.
Functional reference bubbles accomplish this.

#todo Share this note about functional frames. it seems useful
>[!NOTE]
>Bubbles require frames

---
## Procedure
![[Bubble.png|FloatRight]]


<span class=cmdPrompt>Point where the first bubble should be placed:</span>
>Specify the location for the first bubble.

 <span class=cmdPrompt>Point where the second bubble should be placed</span>
 >Specify the location for the second bubble.


As you place the bubble, you will have a ghost-y preview of the bubble, which will assist in accurate placement.
After you place the second bubble, the bubbles will be placed on the layer "AVG_Wire_ID_Anchor".

Bubbles can also be placed as part of the SingleCable & MultiCable commands.

---
#todo move this section into its own file
## Labelling
The bubble block contains 2 attributes, "TAG" which is on the top, and "DWGNUM" which is on the bottom.
Both of these attributes are automatically filled in, and should NEVER be changed manually by the user.
<dl>
	<dt>TAG</dt>
	<dd>Each pair of bubbles will automatically get the next available bubble letter (ignoring "i" and "o").
		If 24 bubbles have been placed, the tool will start creating labels with 2 letters.
		In order to require the use of 3 letters, you would need to create a total of 601 bubbles.  This is unlikely to ever occur.
		</dd>
	<dt>DWGNUM</dt>
	<dd>If one bubble is placed in the drawings "AV-301" and the other in "AV-302", the bubble placed in "AV-301" will have "AV-302" in the lower half,
		and vice-versa</dd>
</dl>

## Things you should NEVER do to bubble blocks
#todo Move this into Drawing Traversal Bubble
- Manually edit the attribute information.
- Move a bubble from one funcframe to another.
- Delete a bubble without deleting it's sibling.
- Delete a bubble without deleting the cables that hit it.
- Copy a bubble.  Use FuncCopy instead.


## Things you probably want to do with the bubbles
#todo Move this into Drawing Traversal Bubble
- Route single- or multi-cables through them.
- Link the bubble to it's sibling.
- Label the bubble.
- Bring bubbles to the front.
- Rename layout names, and the bubbles that live in them.
- Fix the drawing number references on moved bubbles.




---

# BubblesToFront Command


# BubblesToFront
Bring all bubbles to the front (draworder)



## Use
		![[BubbleToFront-Before.png|FloatRight]]
		Occassionally, you may find that your bubbles have been sent to the back, in the draw order.
		This is bothersome, because selecting all of your bubbles and sending them to the front can take some time.
		BubblesToFront corrects this problem.
		Under normal operating conditions, this should never happen.



## Procedure
		![[BubbleToFront-After.png|FloatRight]]
		Upon launching BubblesToFront, all bubbles will be immediately send to the front in the draw order.


---

# BubbleUpdate Command


# BubbleUpdate





---

# BuildRegisteredReferenceObject Command


# BuildRegisteredReferenceObject
`= this.blurb `

AVOID THIS AT ALL COSTS

More documentation of the BuildRegisteredReferenceObject Command


---

# CableComb Command


# CableComb





---

# CableInfo Command


# CableInfo
Get info about a smartcable



<span class=cmdPrompt>Select a cable to see it's info:</span> Select a cable to see its information.  This will display a dialog.
![[CableInfo.png|FloatRight]]
"Cable Type:" - Either SIMPLE if it is contained within a single drawing or BUBBLE if it traverses a bubble.
"Bubble:" - If this cable traverses a bubble, this will be the letter tag in the bubble.
"Label:" - If this cable has been labelled, and that label hasn't been deleted, this will be the contents of the label.

This command was supposed to return way more information, such as time and date of creation, who created it, and some other reactor information which has since become obsolete.


---

# CableLister Command


# CableLister
List all cables and their associated block/end-point info in the drawing




## Use
	GearLister exports a list of cables, and their associated block/endpoint info from a functional drawing to an excel spreadsheet file.
	


## Procedure
	
		
			- {{headerLink(text:Select the cables whose information you want exported|id:cablelistselect)}}
			- {{headerLink(text:AutoCAD analyzes the cables|id:cablelistanalysis)}}
			- {{headerLink(text:Handle the exported data|id:cablelisthandledata)}}
		
	



### Select the cables whose information you want exported
		Select the cables whose information you want to export.
		Your selection will be automatically filtered to only include functional cables.
		


### AutoCAD analyzes the cables
		Each selected cable will be analyzed to find the following properties, if available:
			
				- The other cable, if this cable traverses a bubble.
				- The start and end points of the composite cable.
				- The piece of functional gear at the start and end points, from which the following will be extracted:
					
						- Manufacturer
						- Model
						- Description
					
				
				
				- The functional frame at the start and end points, from which the following will be extracted:
					
						- Room Name
						- Room Number
					
				
				
				- The location box(es) at the start and end points, which will be used to extract the following:
					
						- Location (composed of a concatenation of all containing locations' names)
						- Device block, from which the following will be extracted:
							
								- Device Type
								- Device ID
							
						
					
				
			
		



### Handle the exported data
		Once you've made your selection, the tool will process the drawing for a moment.
		Eventually, AutoCAD will export the cable list to an excel spreadsheet.
		All used cells will be formatted as "text" to ensure proper display of device IDs.
		Each column will also have a filter applied to it, to facilitate navigation of the data.
		You should save this file to your project directory.
		
		![[CableLister-Results.png|Full]]


---

# CablePullFromRiser Command


# CablePullFromRiser





---

# CablePullSchedule Command


# CablePullSchedule
Generate a complete and full cable pull schedule from the contents of a functional drawing




---

# CamCalc Command


# CamCalc
Calculate camera coverage or something else camera related



## Procedure
![[CamCalc-Dialog.png|FloatRight]]

<dl>
	<dt><span class=cmdDialog>Narrow</span> & <span class=cmdDialog>Wide</span></dt>
	<dd>Provide both a narrow and wide angle.
	These are the viewing angles of the camera.</dd>

	<dt><span class=cmdDialogButton>OK</span></dt>
	<dd>to accept the angles.</dd>

	<dt><span class=cmdPrompt>Specify the location of the camera:</span></dt>
	<dd>Specify the camera's location.</dd>

	<dt><span class=cmdPrompt>Specify the distance to the viewer (and angle):</span></dt>
	<dd>Specify the subject's location.</dd>
</dl>



![[CamCalc-Results.png|FloatRight]]
The viewcones will be created as polylines on the layers "AVG_Plan_ViewCone_Wide" & "AVG_Plan_ViewCone_Narrow".


---

# CaptureTexts Command


# CaptureTexts
Capture plines into category lists



Capture selected polyline objects,
and export them as categorized point lists.


---

# CaptureThings Command


# CaptureThings
Capture elements for collection into pointlists for creation of slidypuzzle tiles



Objects drawn as polylines can be a super convenient way to represent stuff,
but getting the point information from the polyline can be a pain.
CaptureThings allows you to select polylines and extract their point information to a list.


---

# CardFrameClone Command


# CardFrameClone
Clone a cardframe-style functional block



## Use
		If you require another cardframe which is nearly identical to an existing cardframe, you cannot simply copy it, as when you edit the cardframe, it will update all instances of the selected block.
		Instead, the cardframe must be cloned, which creates a new block which is identical to the first.
		



## Procedure
		
			- <span class=cmdPrompt>Select the card frame you would like to clone:</span> - Select an existing cardframe.  This must be a block created from MakeCardFrame, CardFrameClone, or CFPartial.
			- <span class=cmdPrompt>Insertion point for gear:</span> - Specify the location for the new cardframe block.
		
		
		The newly placed block will be identical to the original, with the exception that the name will have incremented to the next available number.
		
	
		{{note(text:Cardframe blocks are not pushed to the library, and aren't available through PutGear.)}}



### Things you probably want to do with the cardframes
		
			- Edit the cardframe to change the cards.
			- Split the cardframe visually into 2 or more blocks so that it can fit on the page.
		


---

# CardFrameEdit Command


# CardFrameEdit
Edit a cardframe-style functional block



Allows for the editing of existing cardframe-based functional gear blocks.
## Procedure
CardFrameEdit follows the same procedure, regardless of which frame type you select:

- <span class=cmdPrompt>Select the card frame you would like to edit:</span> - Select a cardframe block.
- Configure the frame with cards.



## Configure the frame with cards
![[MakeCardFrame-CardSelect-Tesira.png|FloatRight]]
Now you must specify what cards go where in the frame.  There are 2 different ways of doing this:

- 
	Select the card type, and add it to the frame.  Works for the following frames:
	
	- Extron AAP
	- Corning Fiber Patch
	- Biamp Tesira
	- Biamp AudiaFlex
	- AMX HydraPort
	
	There are certain rules about what cards are allowed to go in what order, and this dialog takes care of all that thinking.
	The Extron AAP card selector has slightly more options, as the cards are categorized by type and style.
	
	
- ![[MakeCardFrame-CardSelect-DM.png|FloatRight]]
	Select the card type for each specific slot.  Works for the following frames:
	
	- Crestron DM Matrix
	- Extron XTP
	- AMX DGX
	- QSC Q-Sys
	- BSS Soundweb
	
	Except for Input/Output differences, any card is allowed to go in any slot in these frames.
	<dl>
		<dt><span class=cmdDialog>Cascade</span></dt>
		<dd>If this is checked, setting a card will cause the same card to be set in the next slot,
		all the way down the column.
		If you previously set one of the cards later in the column, the cascade will only flow until it hits that slot.
		Cascade is the easiest way of changing a large number of cards at once.
		</dd>
	</dl>
	
	


Upon clicking <span class=cmdDialogButton>OK</span> in the configurator dialog, the selected cardframe block, all other instances of the same block, and partials will be updated with the new card configuration.

{{note(text:Cardframe blocks are not pushed to the library, and aren't available through PutGear.)}}

## Things you probably want to do with the cardframes


- Clone the cardframe to make a new one identical to the first.
- Split the cardframe visually into 2 or more blocks so that it can fit on the page.



---

# CArrow Command


# CArrow
Create an arrow at the end of a cable, add some text



## Use
		Arrows may be placed on the end of cables during the SingleCable command.
		CArrow may be used to add an arrow to an existing cable.



## Procedure
		![[CArrow.png|FloatRight]]
		
			- Select a cable
			- Provide a label
			- Repeat steps 1-2, or press <span class=keyboardKey>Enter</span> to end arrowing
		
		
		### Select a cable
				<span class=cmdPrompt>Select a cable to arrow or <Exit>:</span> Select a single- or multi-cable.
				The location where you select the cable matters.  The end of the cable closest to the selected point is the one which will be labelled with an arrow.
				The other end of the cable will not get an arrow.
				The arrow block will be placed on the same layer as the cable.
				
		
		
		### Provide a label
				Upon arrow block creation, the tool will also create an MText entity next to the arrow, and activate the text editor interface.
				If you press <span class=keyboardKey>Enter</span> without providing a label, the MText entity will be deleted.
				
		


---

# CentreInFrame Command


# CentreInFrame
`= this.blurb `



More documentation of the CentreInFrame Command


---

# CFPartial Command


# CFPartial
Create a partial of a cardframe-style functional block



## Use
		Some larger cardframes can exceed the vertical space of a functional frame,
		or paperspace.  CFPartial allows for the creation of partial cardframe functional gear blocks from existing complete cardframe functional blocks.
		



## Procedure
		CFPartial follows the same procedure, regardless of which frame type you select:
		
			- Select a cardframe.
			- Configure the partial block.
			- Place the new block in the drawing.
		
		
		
		### Select a cardframe
				<span class=cmdPrompt>Select the card frame you would like to create a partial from:</span> - Select an existing cardframe functional block.
				{{note(text:CFPartial only works on the following cardframe types:- Biamp Tesira- Crestron DM- Extron XTP- QSC Q-Sys)}}
		
		
		### Configure the partial block
				![[CardFramePartial.png|FloatRight]]
				Select the starting and ending slots.  The slot names should match the selected frame type.
				You can select the same slot for the starting and ending slot, and it will create a partial block with only that single slot in it.
				If "Use Fixed Connectors" is checked, the fixed connectors on the selected frame will be included in the partial block.
				
		
		
		### Place the cardframe block into the drawing
				![[CardFramePartial-Results.png|FloatRight]]
				Upon accepting the selection of cards, specify the location in the drawing where the partial cardframe should go.
				The partial cardframe block will be named "MANU ~ MODEL Frame #-PARTIAL-S#-E#", where MANU is the manufacturer, MODEL is thecardframe name, # is an auto-incremented number, S# is the starting card location, and E# is the ending card location.
				If the partial is to include the fixed connectors, the block name will include "-F" at the end.
				
				The block will be placed on the layer "AVG_Equipment".
				All functional blocks are created with two attributes, "IP" and "ID", which are positioned beneath the block.  These can be used for any purpose.
		
		
		{{note(text:Cardframe partial blocks are not pushed to the library, and aren't available through PutGear.
		)}}



### Things you probably want to do with the cardframes
		
			- Edit the cardframe to change the cards.
			- Clone the cardframe to make a new one identical to the first.
		


---

# ChangeBubbleLabelSettings Command


# ChangeBubbleLabelSettings
`= this.blurb `



More documentation of the ChangeBubbleLabelSettings Command


---

# ChangeConduitLabelSettings Command


# ChangeConduitLabelSettings
Change settings for selected conduit labels ^75b299



{{note(text:This command requires that this drawing be part of a DeviceManager project.)}}
![[ConduitFill-Results.png|FloatRight]]
## Procedure

	
		- Select one or more conduit labels created using ConduitLabelFromDev.
		- Change any settings you want in the dialog.
	


## The ChangeConduitLabelSettings Dialog
![[ChangeConduitLabelSettings-Dialog.png|FloatRight]]
<dl>
	<dt><span class=cmdDialog>Label Creation</span></dt>
	<dd>Specify what label direction you would like to use.</dd>
	<dd>"Side-Left" and "Side-Right" are for labelling vertical segments.</dd>
	<dd>"Above-Left", "Above-Right", "Below-Left", and "Below-Right" are for labelling horizontal segments.</dd>

	<dt><span class=cmdDialog>Use System</span></dt>
	<dd>It may be necessary to define conduits as belonging to "Systems",
	allowing the contractor who is pulling the cable to group cable by systems to reduce the number of conduits used.
	If the selected conduit for the selected device has a system defined for it, you can check this box and have it included in the label contents.</dd>

	<dt><span class=cmdDialog>Label Contents</span></dt>
	<dd>Specify what properties should be displayed with the conduit label.
	You can specify to show the conduit contents, the conduit size, or both.
	You can also include the fill ratio.</dd>

	<dt><span class=cmdDialogButton>OK</span></dt>
	<dd>Accept the setting, and apply any changes to the conduit labels selected earlier.</dd>
</dl>

## Things you probably want to do with the conduit labels

	- Update the conduit label, based upon changes made within DeviceManager.


---

# ChangeDeviceSettings Command


# ChangeDeviceSettings
`=this.blurb` ^cbcf2c

#task Use the shred notes
>[!NOTE]
>This command requires that this drawing be part of a DeviceManager project.


Upon creation, using PutDevice, a device block will have it's visibility settings stored with it, as was specified in the PutDevice dialog.
These settings can be changed, on a by-instance basis, using ChangeDeviceSettings

---
## Procedure
- Select one or more device blocks created using PutDevice.
- Change any settings you want in the dialog.

---
## The Device Settings Dialog
![[ChangeDeviceSettings-Dialog.png|FloatRight]]<span class=cmdDialog>Include</span>
>Allows you to place power and comm symbols, and add backbox and height information, to the device blocks during placement.
>All of this information is from the device definition.


<span class=cmdDialog>Symbol Side</span>
>If power and comm symbols are being placed, this controls the side of the device block on which the symbols will be placed.

<span class=cmdDialog>Box</span>
>It may be useful to contain the placed device block, power & comm symbols, and attributes within a box, for clarity on the drawing.

<span class=cmdDialog>Box</span>
>Draws a rectangular polyline around the placed objects.

<span class=cmdDialog>Wipeout</span>
>Also creates a wipeout of the same size as the Box, which will occlude things behind/under the placed objects.

<span class=cmdDialog>MLeader</span>
>Allows you to add or remove a leader from a placed device.  You will be asked to draw the new leader individually for each selected device.

<span class=cmdDialogButton>OK</span>
>Accept the current device settings, and apply them to the previous device selection.

<span class=cmdDialogButton>Cancel</span>
>Exit the dialog, don't change any device settings.






---
## Things you probably want to do to the devices

- Update individual devices,based upon changes made to device definitions.
- Link some device blocks.
- Dump a list of devices from the current drawing, using one of the following:
	- DeviceLister.
	- DeviceListerSorted.
	- DeviceListerFromFunc.

- Device blocks are also used in the following functional drawing export tools:

- CableLister
- CableLister2
- CablePullSchedule
- GearLister




---

# ChangeLabelDirections Command


# ChangeLabelDirections
`= this.blurb `



More documentation of the ChangeLabelDirections Command


---

# ChangeLabels Command


# ChangeLabels
`= this.blurb `

---
## Use
After cable labels are placed, it can be tricky to change existing labels' values.
The built-in AutoCAD command **Find** may be used, 
but **ChangeLabels** is purpose built, and should be faster.

Also, labels at both ends of a cable will be replaced at once.

---
## Procedure
![[CLsDialog.png|FloatRight]]To change label values:
- Select an existing label
- Provide a new value in the dialog, and click <span class=cmdDialogButton>OK</span>
The selected label and its sibling (if there is one) will be relabelled.

You may not provide a value which is already in use in another label pair elsewhere on the drawing.
If you do, you will be alerted to this fact, and will need to provide a new, unique label.


---

# ChangeRackSettings Command


# ChangeRackSettings
Change rack visibility settings

---
## Procedure

	
		- Select a rack created from MakeRack
		- Set the rack's settings and labels
	


## Set the rack's settings and labels
![[ChangeRackSettings - Dialog.png|FloatRight]]
Set the visibility settings for the specific rack you are creating
	<dl>
		<dt><span class=cmdDialog>Labels Above Rack</span>
		<dd>Select from the following pieces of information to create as labels above the rack:
			
				- The rack block's name
				- The rack's product name from Middle Atlantic
				- The rack's height
			
		</dd>


		<dt><span class=cmdDialog>RUGuides</span></dt>
		<dd>Guide lines can be created along with the rack block to facilitate placement of gear.
		The lines can also be labelled with the RU position.</dd>
		<dd><span class=cmdDialog>Show</span> will create the objects on a non-plot layer.</dd>
		<dd><span class=cmdDialog>Plot</span> will create the objects on a plotting layer.</dd>

		
		<dt><span class=cmdDialog>Opening Direction</span></dt>
		<dd>Some racks are hinged, their opening direction can be set here.</dd>

		
		<dt><span class=cmdDialog>Labels Below Rack</span>
		<dd>Select from the following pieces of information to create as labels below the rack:
			
				- The rack block's name
				- The rack's product name from Middle Atlantic
				- The rack's height
			
		</dd>
		
		<dt><span class=cmdDialog>Plinth</span></dt>
		<dd>You may want to have a plinth beneath your rack.  Specify that here.
			<dl>
				<dt><span class=cmdDialog>Use Plinth</span></dt>
				<dd>Checking this box toggles the use of a plinth on the current rack.</dd>
			
				<dt><span class=cmdDialog>Height</span></dt>
				<dd>Select the desired plinth height.  The value is in Inches.</dd>
			</dl>
			
			If you have previously used PutRackGear to place gear in this rack, changing the plinth height will cause that gear to shift up or down to maintain it's location in the rack.
			Elements you have manually placed will need to be manually maintained.
		</dd>
		
		<dt><span class=cmdDialog>Person</span></dt>
		<dd>Check this box to include a 2D person in elevation to the left of the rack.</dd>
		
		<dt><span class=cmdDialog>Rear Mounting</span></dt>
		<dd>Check this box to enable rear mounting in this rack.  
		If rear mounting is active, the rack will be drawn with an additional "Rear Mounting" section, 
		and constrained rack gear placement will use the rear RU positions as legal options.
		</dd>
	</dl>



## Things you probably want to do with the rack drawing


	- Put gear into the rack
	- Create power distribution in the rack
	- List the gear in a rack



---

# ChangeWeld Command


# ChangeWeld
Change an existing weld symbol


---
## Use
The Weld command creates weld symbols as blocks with editable attributes.
Any of the text properties may be simply edited as any attribute would be. 
If you want to change a non-text property of a weld symbol,
ChangeWeld allows you to do so, altering the weld symbol block in place.


---
## Procedure

- #Select a weld symbol
- #Change its settings in dialog

---
### Select a weld symbol
![[Weld-Results.png|FloatRight]]
Select a weld symbol block created with Weld.

---
### Change its settings in dialog
![[Weld-Dialog.png|FloatRight]]Upon selection of a valid weld symbol block, its properties will be analyzed, and the dialog from Weld will be displayed.
The settings can be changed in the dialog, and when <span class=cmdDialogButton>OK</span> is pressed, the weld symbol block will be updated in place, instead of drawing the leader.

---

# CheckForPBInfo Command


# CheckForPBInfo
Check a selected object for it's PatchBay object type




---

# CheckMark Command


# CheckMark
`= this.blurb `



More documentation of the CheckMark Command


---

# ChuckMark Command


# ChuckMark
`= this.blurb `



More documentation of the ChuckMark Command


---

# CloneGear Command


# CloneGear
Clone an existing functional gear block



## Use
		Create an exact copy of an existing piece of functional gear, with changes to the header.



## Procedure
		
			- Select a piece of functional gear to be cloned
			- Specify new header information
			- Place the new block in the drawing
			- Make any required additional changes to the new block and push it to the library
		
		
		
		
		### Select a piece of functional gear to be cloned
				<span class=cmdPrompt>Select the gear to clone:</span> - Select the piece of gear which you would like to create a copy of.
				This must be a functional gear block which was originally created with CloneGear.
		
		
		### Specify new header information
				![[MakeGearDialog1.png|FloatRight]]
				The MakeGear dialog will be displayed, showing the information of the selected block.
				Provide new information, and click <span class=cmdDialogButton>OK</span>.  If you provide information for a block which already exists, you will be asked if you want to redefine.
				You can create an attributed block from a non-attributed block, and vice-versa.
		
		
		### Place the new block in the drawing
				<span class=cmdPrompt>Insertion point for gear:</span> Upon accepting the new information, place the new block into the drawing.
		
		
		### Make any required additional changes to the new block and push it to the library
				![[CloneGearReminder.png|FloatRight]]
				The newly created block exists in the current drawing, and has also been pushed to the library.
				However, if you make changes to the block (using **BlockEditor** you will need to manually push the block.
		


### Things you can do to functional gear
		
			- Create new functional gear.
			- Put the gear into a functional drawing.
			- Flip the gear horizontally, to swap inputs and outputs.
			- Push the gear back to the library, after making changes to the block.
			- Compile a list of selected gear.
		


---

# ClonePanel Command


# ClonePanel
`= this.blurb `



More documentation of the ClonePanel Command


---

# CollectPatchCables Command


# CollectPatchCables
Collect all cables hitting loose patchpoints for a specific patchbay, apply them and their labels to the func patchbay in the master patchbay block




---

# CommandUseAnalysis Command


# CommandUseAnalysis
Show all user's command use statistics in tables



Create a number of tables which detail user's use of commands.


---

# CommandUseConflictResolution Command


# CommandUseConflictResolution



The stats files collected by the command use analysis tool will occasionally become conflicted,
due to dropbox issues.
CommandUseConflictResolution attempts to read all command use stats files,
along with the conflicted copies, and merge the data within, to reduce the files down to a single file.


---

# ConduitCombiner Command


# ConduitCombiner
`= this.blurb `



More documentation of the ConduitCombiner Command


---

# ConduitDelete Command


# ConduitDelete
`= this.blurb `



More documentation of the ConduitDelete Command


---

# ConduitDLoop Command


# ConduitDLoop
Remove the filleted corners from conduits



## Use
		Looped conduits look nice, but are significantly more difficult to manipulate, because of all of their vertices.
		ConduitDLoop removes the filleted corners from all selected conduits.



## Procedure
		Select some previously looped conduits,
		or polylines drawn on the layer "AVG_CONDUIT",
		and they will all have their fillets removed.
		
		
		The opposite command, ConduitLoop,
		causes the conduits to have fillets applied to their corners.



### Things you probably want to do with the conduits:
		
			- Add fillets to the conduits
			- Label conduit contents, as specified in DeviceManager
			- Label conduit contents, specified manually
		


---

# ConduitFill Command


# ConduitFill
Choose cables to fill, and then label a conduit in a riser drawing.


>[!NOTE]
>This is the oldest version of this command, but the least dependent.
>
>This version of the command does not depend upon DeviceDefinitions having been set #todo explain this
>
>You might want to use the better command ConduitFillFromDev, or better yet, ConduitFillAmazing

![[ConduitFill-Results.png|FloatRight]]
## Procedure
- Use #The ConduitFill Dialog to define a conduit label
	- Select cable types to go in the conduit.
	- Specify a label creation mode.
	- Specify a label placement offset, if applicable.
	- Specify a system, if applicable.
	- Specify what label contents to include.
	- Choose a conduit size.
- Place conduit labels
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


---

# ConduitFillAmazing Command


# ConduitFillAmazing





---

# ConduitFillFromDev Command


# ConduitFillFromDev
Get conduit info from device selection, then label conduits with a conduit label ^a7dd3e
>[!NOTE]
>This command requires that this drawing be part of a DeviceManager project.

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
>Lists all devices as defined in DeviceManager.

<span class=cmdDialog>Conduit Info</span>
>List all the conduits for the selected device, as defined in DeviceManager.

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

- Change the conduit label settings, to change the label contents.
- Update the conduit label, based upon changes made within DeviceManager.


---

# ConduitLoop Command


# ConduitLoop
Apply fillets to the corners of conduits

## Use
After you have drawn all your conduits, it looks nice to have them all filleted.
ConduitLoop allows you to quickly fillet your conduits with a consistent and reasonable radius.

## Procedure
Select some conduits
or polylines drawn on the layer "AVG_CONDUIT",
and they will all have a consistent fillet radius applied to their corners.


The opposite command, ConduitDLoop,
will remove the fillets from the corners of conduits.


- Like the Loop command,
you should avoid running ConduitDLoop on a conduit more than once.

- Unlike the Loop command,
ConduitLoop does not apply any jumps, or loops,
so the name is actually really bad.




### Things you probably want to do with the conduits:

- Remove fillets from the conduits
- Label conduit contents, as specified in DeviceManager
- Label conduit contents, specified manually
		


---

# ConnectionDetail Command


# ConnectionDetail
Select connectors from a central database, create connection detail geometry



## The Device Chooser dialog
![[ConnectionDetail-DialogStart.png|FloatRight]]
The first dialog which appears is to be used to select two components' ports which you want to connect.
<dl>
	<dt><span class=cmdDialogButton>Select</span></dt>
	<dd>Select a port from a component in the connection detail database.</dd>

	<dt><span class=cmdDialogButton>Okay</span></dt>
	<dd>Accept the selected components, and place the detail into a functional drawing.</dd>
	
	<dt><span class=cmdDialogButton>Cancel</span></dt>
	<dd>Exit the dialog, don't make a connection detail drawing.</dd>
</dl>



## The Device Selector Dialog
![[ConnectionDetail-DevSelect-Dialog.png|FloatRight]]

<dl>
	<dt><span class=cmdDialogButton>Select From Dwg</span></dt>
	<dd>Allows you to select a functional gear block, and it's information will be used in the fields below.</dd>

	<dt><span class=cmdDialog>Manufacturer</span></dt>
	<dd>Select an existing manufacturer from the drop-down, or specify one that doesn't yet exist in the edit box.</dd>

	<dt><span class=cmdDialog>Model</span></dt>
	<dd>Select an existing model from the drop-down, or specify one that doesn't yet exist in the edit box.</dd>

	<dt><span class=cmdDialog>Port</span></dt>
	<dd>Select an existing port from the drop-down.</dd>

	<dt><span class=cmdDialogButton>New Port</span></dt>
	<dd>Create a new port for the current Model and Manufacturer.  This will send you to the Port Editor dialog.</dd>

	<dt><span class=cmdDialogButton>Edit Port</span></dt>
	<dd>Edit the currently selected port.  This will send you to the Port Editor dialog.</dd>

	<dt><span class=cmdDialogButton>Delete Port</span></dt>
	<dd>Delete the currently selected port.</dd>

	<dt><span class=cmdDialogButton>OK</span></dt>
	<dd>Accept the currently selected port, and apply it to the Device Chooser dialog.</dd>

	<dt><span class=cmdDialogButton>Cancel</span></dt>
	<dd>Discard any changes, and return to the Device Chooser dialog.</dd>
</dl>



## The Port Editor dialog
![[ConnectionDetail-Dev-PortName.png|FloatLeft]]
![[ConnectionDetail-Dev-PortEditor.png|FloatRight]]
If creating a new port, you will be asked to name the port.  The port name must be unique across a given component.
Every port is made up of one or more connector.  Each connector is made up of one or more pins.

<dl>
	<dt><span class=cmdDialog>Connector</span></dt>
	<dl>
		<dt><span class=cmdDialogButton>Add</span></dt>
		<dd>Adds a new connector to the current port.</dd>

		<dt><span class=cmdDialogButton>Delete</span></dt>
		<dd>Deletes the currently selected connector from the current port.</dd>
	</dl>

	<dt><span class=cmdDialog>Pins</span></dt>
	<dl>
		<dt><span class=cmdDialogButton>Add</span></dt>
		<dd>Adds a new pin to the currently selected connector.</dd>

		<dt><span class=cmdDialogButton>Edit</span></dt>
		<dd>Edit the currently selected pin.</dd>

		<dt><span class=cmdDialogButton>Delete</span></dt>
		<dd>Delete the currently selected pin.</dd>
	</dl>
</dl>


## Detail Creation
![[ConnectionDetail-Results.png|FloatRight]]
Upon clicking <span class=cmdDialogButton>Okay</span> on the Device Chooser dialog,
You will be asked to place the detail.
Once the detail is placed, you will have to add more wiring.
A single wire will have been placed as part of the detail, copy it, or at least use its layer when drawing wires.
Overything which is created with ConnectionDetail is simple AutoCAD objects which can be altered however is necessary.


---

# ConnStretch Command


# ConnStretch
Move some stuff by a set number of connector spaces



## Use
		Due to the fact that functional drawings are drawn on a grid, and that many tools depend on objects being precisely on the grid,
		working on the grid is a good habit to form.
		ConnStretch allows you to stretch drawing elements up or down by a set number of connector spaces,
		which could simplify the process of shifting things around on a drawing.



## Procedure
		<span class=cmdPrompt>Select objects:</span> Select some objects that you want to move down.
		<span class=cmdPrompt>How many connectors down:</span> Provide an integer, the number of connector spacings down you want the selected objects to move.
		If you want the objects to move upwards on the page, simply provide a negative number, and the selected objects will move up by the specified number of connector spacings.
		{{note(text:This is actually a stretch command, not a move command, so you are able to select a piece of gear as well as it's cables, and they should all stretch just like when using Stretch.)}}


---

# CorrectLinkLines Command


# CorrectLinkLines
`= this.blurb `



More documentation of the CorrectLinkLines Command


---

# CreateManyBlocks Command


# CreateManyBlocks
Create an arbitrary number of blocks.



Creates a specified number of blocks, for use in testing.
![[CreateManyBlocks.png|FloatLeft]]
The user will be asked how many blocks they would like to create.  The specified number of blocks is created and placed in modelspace.
The blocks will be created with the name "RandomBlock - #" where # is a number between 1 and the number specified by the user.
The blocks which are created are composed of a polyline around the outside, and a single MText item inside.  The MText will have it's value set to the number of the block.


---

# CSpare Command


# CSpare
Mark a cable as spare



## Use
		A cable may be made a spare during the SingleCable.
		CSpare may be used to add a spare loop to an existing cable.



## Procedure
		![[CSpare.png|FloatRight]]
		
			- Select a cable
			- Repeat step 1, or press <span class=keyboardKey>Enter</span> to end sparing
		
		
		### Select a cable
				<span class=cmdPrompt>Select a cable to make spare or <Exit>:</span> Select a single- or multi-cable.
				Both ends of the selected cable will have a spare block placed on them.
				The spare block will be placed on the same layer as the cable.
		


---

# CustCable Command


# CustCable





---

# CycLabels Command


# CycLabels
Create labels from cable selection



{{note(text:Incrementing works differently for the CycLabels command.
When the label is incremented, the tool will move to the next prefix in the list.
Upon reaching the end of the prefix list, the tool will then increment the number, and go back to the start of the prefix list.)}}

## Procedure
- Specify labelling settings in the dialog.
	   - Select a cable to apply the current label to.
	   - Repeat step 2 until all necessary cables have been labelled.


## The Cyclic Labels dialog
![[CycLabelsDialog.png|FloatRight]]

	<dl>
		<dt><span class=cmdDialog>Empty labels</span></dt>
		<dd>Check this if you would like to create labels with no text in them.  The "label information" section will be disabled.</dd>

		<dt><span class=cmdDialog>Cable Prefixes:</span></dt>
		<dd>Specifies the prefixes to be used with the labels.
			<dl>
				<dt><span class=cmdDialogButton>Edit</span></dt>
				<dd>Edit the list of prefixes to be used.  This will display the prefix list dialog.</dd>
			</dl>
		</dd>

		<dt><span class=cmdDialog>Desired Cable Number:</span></dt>
		<dd>Specify the desired starting cable number.  The tool will automatically figure out what the next available number is, given the current prefix and starting number.
		This number will automatically increment while labelling cables.</dd>

		<dt><span class=cmdDialog>Use a set length</span></dt>
		<dd>Check this if you would like the tool to automatically pad the label out to a specific length</dd>
		<dt><span class=cmdDialog>(Consistent Length Edit box)</span></dt>
		<dd>Supply the target length in the edit box.</dd>

		<dt><span class=cmdDialog>Override Mode</span></dt>
		<dd>Defines the current override mode.  Select from the following options:
			<dl>
				<dt><span class=cmdDialog>Safe</span></dt>
				<dd>Never creates a duplicate label, will simply skip numbers if there is already a label with the current number.</dd>

				<dt><span class=cmdDialog>Confirm</span></dt>
				<dd>If the tool is about to create a duplicate label, will ask the user to confirm first.</dd>

				<dt><span class=cmdDialog>Override</span></dt>
				<dd>Doesn't give a shit, just creates labels regardless of duplication potential.</dd>
			</dl>
		</dd>

		<dt><span class=cmdDialog>Next available label:</span></dt>
		<dd>Provides a preview of the next available label.</dd>

		<dt><span class=cmdDialog>Label Creation</span></dt>
		<dd>Defines the current creation mode.  Select from the following options:
			<dl>
				<dt><span class=cmdDialog>Both (where allowed)</span></dt>
				<dd>Creates labels on both ends of the selected cable, or only the output if the cable is too short.</dd>

				<dt><span class=cmdDialog>Inputs only</span></dt>
				<dd>Creates only labels on inputs.  If the cable connects 2 inputs, both ends of the cable will be labelled.  If the cable connects 2 outputs, neither end will be labelled.</dd>
				
				<dt><span class=cmdDialog>Outputs only</span></dt>
				<dd>Creates only labels on outputs.  If the cable connects 2 outputs, both ends of the cable will be labelled.  If the cable connects 2 inputs, neither end will be labelled.</dd>
			</dl>
		</dd>
	</dl>


## The Cyclic Prefix List dialog
![[CycLabelsPrerfixes.png|FloatRight]]

	<dl>
		<dt><span class=cmdDialog>Prefixes</span></dt>
		<dd>Lists the prefixes to be used with the labels.</dd>

		<dt><span class=cmdDialogButton>Add</span></dt>
		<dd>Adds the contents of the adjacent text box to the Prefixes list.</dd>

		<dt><span class=cmdDialogButton>Delete</span></dt>
		<dd>Deletes the currently selected prefix from the Prefixes list.</dd>

		<dt><span class=cmdDialogButton>Clear</span></dt>
		<dd>Deletes all prefixes from the Prefixes list.</dd>

		<dt><span class=cmdDialogButton>OK</span></dt>
		<dd>Accept changes to the Prefixes list, and return the the CycLabels dialog.</dd>
	</dl>



## Actual labelling
![[CycLabels.png|FloatRight]]
Upon accepting the settings in the Labels dialog by clicking <span class=cmdDialogButton>OK</span>, you can start labelling cables.


<dl>
	<dt><span class=cmdPrompt>Select the cable to label - (L103): or [Skip/End]<End>:</span></dt>
	<dd>Select a single- or multi-cable to label.
	If you select a cable which doesn't currently have labels associated with it, the cable will be labelled with label blocks at either end of the cable.
	The tool will automatically increment the label number, according to the Override Mode setting from the dialog.
	The labels will be placed on the layer "AVG_Wire_ID_Text".
	</dd>
</dl>

## Options
<dl>
	<dt><span class=cmdPrompt>Skip</span></dt>
	<dd>Skip the number being shown in the prompt.  This will increment the label number, according to the Override Mode setting from the dialog.</dd>
	
	<dt><span class=cmdPrompt>End</span></dt>
	<dd>End the Labels command.  Pressing <span class=keyboardKey>Enter</span> has the same effect.</dd>
</dl>

## Things you should NEVER to with the labels

	
		- Never delete one label without deleting it's sibling, if there is one.
		- Never copy labels onto other cables.  Those cables won't recognize their labelled-ness unless they are directly labelled.
		- Never move a label independent of the cable it was labelling.  Move them together if you ever do.
	


## Things you probably want to do with the labels

	
		- Change the contents of labels one at a time.
		- List the labels that are found in the current drawing.
		- Balance cables that only have one label.
		- Find unlabelled cables.
		- Dump labels to an excel spreadsheet, for brady label printing.
	


---

# DCLParse Command


# DCLParse
Parse a dcl file, ideally to find the names of all the tiles



Parse a dcl file, in order to find the names of all the tiles.


---

# DealerPricing Command


# DealerPricing
Present the user with access to dealer pricing files and info



![[DealerPricing-Dialog.png|FloatRight]]
Please be patient as the dialog opens, scanning the DealerPricing folder and spreadsheet take some time.
{{devNote(text:The "Wait" dialog should be used during scanning, to appease the impatient users.)}}
Select a category and manufacturer from the drop-down lists.
Upon selecting a manufacturer, the rest of the dialog will refresh with new information.
Here, you can find telephone numbers for various agents, such as the company, the representative, etc.

The following buttons are variously available, based upon availability of different data:
<dl>
	<dt><span class=cmdDialogButton>Email Representative</span></dt>
	<dd>If a email address is found,
	clicking this button will start an email to the representative in your Outlook client.</dd>

	<dt><span class=cmdDialogButton>Manufacturer Website</span></dt>
	<dd>If a manufacturer website is found,
	clicking this button will attempt to open the website in your default web browser.</dd>

	<dt><span class=cmdDialogButton>Dealer Pricing Website</span></dt>
	<dd>If a dealer pricing website is found,
	clicking this button will attempt to open the website in your default web browser.</dd>

	<dt><span class=cmdDialogButton>Distributor Website</span></dt>
	<dd>If a distributor website is found,
	clicking this button will attempt to open the website in your default web browser.</dd>

	<dt><span class=cmdDialogButton>Dealer Pricing File</span></dt>
	<dd>If a dealer pricing file is found in the dealer pricing folder,
	clicking this button attempts to open that file.</dd>

	<dt><span class=cmdDialogButton>PDF Brochure</span></dt>
	<dd>If a PDF brochure is found in the dealer pricing folder,
	clicking this button attempts to open that PDF.</dd>
</dl>

Clicking <span class=cmdDialogButton>OK</span> will close the Dealer Pricing Information dialog.


---

# DeleteCables Command


# DeleteCables
`= this.blurb `



More documentation of the DeleteCables Command


---

# DeleteCablesAndLabels Command


# DeleteCablesAndLabels
`= this.blurb `



More documentation of the DeleteCablesAndLabels Command


---

# DeleteFuncFrame Command


# DeleteFuncFrame
`= this.blurb `



More documentation of the DeleteFuncFrame Command


---

# DeleteLabels Command


# DeleteLabels
`= this.blurb `



More documentation of the DeleteLabels Command


---

# DeLoop Command


# DeLoop
Remove all filleting and intesection loops from a selection of cables


---
## Use
![[CablesLooped.png|FloatRight]]Cables are drawn as polylines without any fillets on the corners, as they are easier to work with, stretch, etc, if they are composed of only straight lines.		However, when it comes time to print the functional drawing, it looks nicer if the cables have filleted corners, and also that the cables appear to jump over each other where they cross.		After the cables have been looped, it may be necessary to make some changes, and that's easier if the cables don't have loops.  This can be accomplished by running the command DeLoop
![[CablesUnlooped.png|FloatRight]]


---
## Procedure
<span class=cmdPrompt>Select objects:</span> Select the cables that you want to have de-looped.
The DeLoop command doesn't need to analyze cables against each other, so selecting more cables won't cause the command to take longer.

DeLoop is the opposite of the command LOOP


---

# DelPoints Command


# DelPoints
Delete all points in the drawing



Points can be really annoying.
The following system variables control the visibility of points:
<dl>
	<dt>PDMODE</dt>
	<dd>Controls the type of point.  Common vaues:
		
			- 0 - A point
			- 1 - Nothing
			- 2 - A + sign
			- 3 - An X sign
		
	</dd>

	<dt>PDSIZE</dt>
	<dd>Controls the size of points.
	A positive number will make the point that many units large in modelspace,
	a negative number will maje the point that percentage of the current zoom.
	</dd>
</dl>


DelPoints will delete all points in the current space.


---

# DetailCallout Command


# DetailCallout
Create a detail callout



## Use
		![[DCallout-Results.png|FloatRight]]
		It is occasionally necessary to point to some component on a drawing,
		and indicate that there is a detail drawing of that component.
		The standard detail callout is a divided circle with a leader.
		The attribute in the top half of the circle represents a detail number or ID,
		the lower attribute represents the drawing number where the detail can be found.



## Procedure
		
			
				- {{headerLink(text:Provide the tag and drawing number of the detail|id:dcalldlg)}}.
				- {{headerLink(text:Draw a leader and place the detail callout block|id:dcalldraw)}}.
				- {{headerLink(text:Deal with the created detail callout|id:dcalldeal)}}.
			
		

		{{note(text:SetDrawingScaleType will be automatically run if needed at the start of the command.)}}

		### Provide the tag and drawing number of the detail
				![[DCallout-Dialog.png|FloatRight]]

				<span class=cmdDialog>Detail #</span>Provide the ID of the specific detail that you are calling out.
							It does not need to be only numbers, it may be any characters.
							There is no means of checking the detail number against specific details,
							and there is no means of ensuring no duplicate tags.  Take care.
							
				

				<span class=cmdDialog>DWG #</span>Provide the drawing number where the detail can be found.
				

				<span class=cmdDialog>OK</span>Accept the current settings,
					and proceed to {{headerLink(text:draw the leader|id:dcalldraw)}}
				

				<span class=cmdDialogButton>Cancel</span>Exit DetailCallout without creating a leader.
				
					
		

		### Draw a leader and place the detail callout block
				You will now be tasked with drawing the leader.

				<span class=cmdPrompt>Start point: </span>Select the starting point for the leader.
							This will be the location of the arrow head.
				

				<span class=cmdPrompt>Specify the next point or [End/Undo]<End>: </span>Keep selecting points until you are satisfied with the placement.
								If the second point is too close to the first, the arrow may not appear.
								Pressing <span class=keyboardKey>Escape</span> at any time will end the command and delete the leader under construction.
								

								<span class=cmdPrompt>End</span>This will end point selection.
												Pressing <span class=keyboardKey>Enter</span> will cause this.
								

								<span class=cmdPrompt>Undo</span>Undo the previous point selection.
								

								Once you end the point selection, your detail callout should be complete.
				
		

		### Deal with the created detail callout
				Some things that you should know about the newly created detail callout:
				
					- The tag and drawing number may be changed after the callout is created.
						Simply double-click on the text, and the attribute editor will be displayed.
						
					- The detail callout is a multi-leader with the block connected to it.
						
							- If you move the callout block, the leader will stay connected.

							![[DCallout-MLeaderEditButtons.png|FloatRight]]
							
							- More leader arrows may be added or removed from the leader,
								using the built-in command MLeaderEdit,
								whose buttons can be found on the MLeader toolbar.
								
							![[DCallout-Resultsx2.png|FloatRight]]
						
					
				
		


---

# DetailManager Command


# DetailManager
`= this.blurb `



More documentation of the DetailManager Command


---

# DetailTitle Command


# DetailTitle
Create a detail title




---

# DevConnect Command


# DevConnect
Connect devices within a riser drawing




---

# DeviceAttSize Command


# DeviceAttSize
`= this.blurb `



More documentation of the DeviceAttSize Command


---

# DeviceAudit Command


# DeviceAudit
`= this.blurb `



More documentation of the DeviceAudit Command


---

# DeviceLabeller Command


# DeviceLabeller
Label devices in a variety of interesting ways



## Use
		Device blocks are useless unless they are labelled with ID tags.
		The PutDevice command has the ability to label devices during placement,
		but it may be desirable to place devices without labels, or re-label devices after they've been placed.
		Also, SpkrPlan creates un-labelled device blocks.


## Procedure
		
			
				- {{headerLink(text:Set labelling options in dialog|id:devlabdlg)}}
				- {{headerLink(text:Label device blocks|id:devlabuser)}}
			
		

		### Set labelling options in the DeviceLabeller dialog
				![[DeviceLabeller-Dialog.png|FloatRight]]

				<span class=cmdDialog>Labelling</span>
						Define the contents of the label.
						Devices are labelled in an incrementing fashion
						

						<span class=cmdDialog>Prefix</span>Provide a constant prefix which will be concatenated to the beginning of the label string, with a hyphen.
						

						<span class=cmdDialog>Suffix</span>Provide a constant suffix which will be concatenated to the end of the label string, with a hyphen.
						

						<span class=cmdDialog>Start #</span>Provide the desired starting number.
									If <span class=cmdDialog>Safe Mode</span> is set to "Only Empty Devices",
									and there is already a block with the specified label,
									the Start # will be incremented until that is no longer the case.
						

						<span class=cmdDialog>Preview</span>Generates a preview of the next available label,
									as per the <span class=cmdDialog>Labelling</span> and <span class=cmdDialog>Safe Mode</span> settings.
									The generated device label will be composed in the following way:
									[Prefix]-[Start #]-[Suffix]
									If there is no prefix, a hyphen won't be used at the beginning.
									If there is no suffix, a hyphen won't be used at the end.

						
				

				<span class=cmdDialog>Blocks</span>
						Select which kinds of devices to be affected by the DeviceLabeller:


						<dl>
							<dt><span class=cmdDialog>Both</span></dt>
							<dd>All devices are able to be labelled.</dd>
							
							<dt><span class=cmdDialog>Devices</span></dt>
							<dd>Only hexagonal device blocks are able to be labelled.</dd>

							<dt><span class=cmdDialog>Speakers</span></dt>
							<dd>Only wall and ceiling speaker devices blocks are able to be labelled.</dd>
						</dl>
				

				<span class=cmdDialog>Selection Method</span>
						Select the device selection method:

						<dl>
							<dt><span class=cmdDialog>Manual Selection</span></dt>
							<dd>You will manually select the devices you want labelled.</dd>

							<dt><span class=cmdDialog>All Blocks in DWG</span></dt>
							<dd>You will not be given the chance to select devices, they will all be selected.</dd>
						</dl>
				

				<span class=cmdDialog>Safe Mode</span>
						Select how to deal with devices which have already been labelled:
						<dl>
							<dt><span class=cmdDialog>Only Empty Devices</span></dt>
							<dd>Only devices whose Tag attribute is empty or "#" will be labelled.</dd>

							<dt><span class=cmdDialog>All Devices (DANGER)</span></dt>
							<dd>All devices will be able to be re-labelled.
							Duplicate checking will also be disabled if this option is selected.
							This is a really dangerous option, which is why it says <span class=cmdDialog>DANGER</span> next to it.
							Be careful!</dd>
						</dl>
				

				<span class=cmdDialogButton>Reset All Labels</span>Resets the labels in all device blocks in the current drawing to "#".
				

				<span class=cmdDialogButton>OK</span>Accept the current labelling settings,
						and proceed to {{headerLink(text:label device blocks|id:devlabuser)}}.
				

				<span class=cmdDialogButton>Cancel</span>Exit the command, don't label any devices.
				
					
		


		### Label device blocks
				You will be sent back out to modelspace, with the following prompt:

				<span class=cmdPrompt>Select Objects:</span>

				
				Select any device blocks you would like to label.
					You may select them one at a time, or many at once.
					If you select many at once, they will be labelled in the order in which they were created.

				Press <span class=keyboardKey>Enter</span> or <span class=keyboardKey>Cancel</span> at any time to stop labelling devices.


				After devices have been labelled, and the DeviceLabeller has been terminated,
					each individual labelling event may be undone one at a time, using the built-in AutoCAD command Undo.
					
		


---

# DeviceLister Command


# DeviceLister
Extract information about devices in the current drawing




## Use
	DeviceLister exports a list of cables, and their associated block/endpoint info from a functional drawing to an excel spreadsheet file.
	


## Procedure
		
			
				- {{headerLink(text:Select the device and drawing properties to be exported|id:devlistprops)}}
				- {{headerLink(text:Select the device blocks whose information you would like exported|id:devlistselect)}}
				- {{headerLink(text:Handle the exported data|id:devlisthandledata)}}
			
		
		
		### Select the device and drawing properties to be exported			
				![[DeviceLister-Props-Floorplan.png|FloatRight]]
				A dialog will appear in which you will select the device and drawing properties to be exported.
				There are a number of device properties which are shared among all drawing types,
				then some drawing-specific properties which will only be available if you are in the correct drawing type:
				
				### Device Manager properties
					
						The device properties are either extracted from attributes in the device block,
							or from the DeviceManager device definition.
							
						<span class=cmdDialog>Device Type</span>
								The device type is extracted from an attribute in the device block.
						

						<span class=cmdDialog>Device ID</span>
								The device ID is extracted from an attribute in the device block.
						
						
						<span class=cmdDialog>Combined</span>
								The device type and ID can be combined into a single field in the output.
									Check this box to combine the type and ID.
								
						
						
						<span class=cmdDialog>Device Name</span>
								The Device Name is extracted from the DeviceManager definition for the device.
						
						
						<span class=cmdDialog>Conduit Info</span>
								The Conduit Info is extracted from the DeviceManager definition for the device.
						
						
						<span class=cmdDialog>Power Info</span>
								The Power Info is extracted from the DeviceManager definition for the device.
						
						
						<span class=cmdDialog>Comm Info</span>
								The Comm Info is extracted from the DeviceManager definition for the device.
						
						
						<span class=cmdDialog>Backbox Type</span>
								The Backbox Type is extracted from the DeviceManager definition for the device.
						
						
						<span class=cmdDialog>Mounting Height</span>
								The Mounting Height is extracted from the DeviceManager definition for the device.
						
						
						<span class=cmdDialog>Description</span>
								The Description is extracted from the DeviceManager definition for the device.
						
				
				
				### Floorplan drawing properties
						![[DeviceLister-Props-Floorplan.png|FloatRight]]
						When run from within a Floorplan drawing, DeviceLister will display the Floorplan Properties dialog.
						This gives you access to the MakePlanRoom room properties.
						A device placed within the confines of a MakePlanRoom room definition will be considered to be "in" that room, 
						and the room's properties can be extracted with the device itself.
						
						
						<span class=cmdDialog>Floor</span>
								Refers to the floor on which this room is located.
						
						
						<span class=cmdDialog>Room Name</span>
								Refers to the room's name.
						
						
						<span class=cmdDialog>Room #</span>
								Refers to the room's number.
						
				
				
				### Riser drawing properties
						![[DeviceLister-Props-Riser.png|FloatRight]]
						When run from within a riser drawing, DeviceLister will display the Riser properties dialog.
						This gives you access to the MakePlanRoom room properties.
						
						The plan is that, from a riser drawing in which MakeRiserFromFloorplans has been run,
						the floor and room properties would be read for each separate drawing, and compiled together, 
						as if you had run DeviceLister from each floorplan drawing.
						
						<span class=cmdDialog>Floor</span>
								Refers to the floor on which this room is located.
						
						
						<span class=cmdDialog>Room Name</span>
								Refers to the room's name.
						
						
						<span class=cmdDialog>Room #</span>
								Refers to the room's number.
						
				
				
				### Functional drawing properties
						![[DeviceLister-Props-Functional.png|FloatRight]]
						When run from within a Functional drawing, DeviceLister will display the Functional Properties dialog.
						This gives access to the functional drawing properties based on the placement of the device block.
						
						
						<span class=cmdDialog>Locations</span>
								Locations are extracted from Location Boxes.
								See GearLister Frames for more info.
						
						
						<span class=cmdDialog>Room Number</span>
								Room Number is extracted from the containing Functional Frame. 
								See GearLister Frames for more info.
						
						<span class=cmdDialog>Room Name</span>
								Room Name is extracted from the containing Functional Frame.  
								See GearLister Frames for more info.
						
						<span class=cmdDialog>Dwg Number</span>
								Dwg Number is extracted from the containing Functional Frame.  
								See GearLister Frames for more info.
						
				
		
		
		
		### Select the device blocks whose information you would like exported
				You are now tasked with selecting the device blocks whose information you would like exported.
				Select the devices manually (your selection will be automatically filtered to only select devices),
				or type <span class=cmdPrompt>All</span> to select everything.
				
				In a riser drawing, it is likely that you will not select the devices in the same manner.
		
		
		
		### Handle the exported data
				Once you've made your selection, the tool will process the drawing for a moment.
				Eventually, AutoCAD will export the device list to an excel spreadsheet.
				All used cells will be formatted as "text" to ensure proper display of device IDs.
				Each column will also have a filter applied to it, to facilitate navigation of the data.
				You should save this file to your project directory.
				
				![[DeviceLister-Results.png|Full]]
		


---

# DeviceListerDumb Command


# DeviceListerDumb





---

# DeviceManager Command


# DeviceManager
Manage devices for a project

---
## Procedure
DeviceManager manages the details and requirements for all devices across a project.
These details are edited in a series of dialogs.

- For each device you want to define,
	- Add the device from #The Device Manager dialog 
	- Set the device information in #The Device Details dialog, which can include the following:
		- Changing conduit info in #The Conduit Info dialog 
		- Set power requirements in #The Power Selector dialog 
		- Set comm requirements in #The Comm Selector dialog 
	- Set devices footnotes in #The Devices Footnote editor

---
## The Device Manager dialog
![[DeviceManager-Dialog-Main.png|FloatRight]]Displays all DeviceManager device definitions, and allows you to edit any single definition.

<span class=cmdDialog>Devices</span>
>Displays a list of all current device definition for the current project.

<span class=cmdDialog>Device Info</span>
>Displays the device information for the device currently selected in the <span class=cmdDialog>Devices</span> listbox.

<span class=cmdDialogButton>Add</span>
>Add a new device to the device listings.
>Launches #The Device Details dialog

<span class=cmdDialogButton>Delete</span>
>Deletes the device currently selected in the <span class=cmdDialog>Devices</span> listbox.

<span class=cmdDialogButton>Up</span>
>Move the currently selected device up in the list.

<span class=cmdDialogButton>Down</span>
>Move the currently selected device down in the list.

<span class=cmdDialogButton>Sort Devices</span>
>Sort the device list by device type

<span class=cmdDialogButton>Import Listings</span>
>Import device listings from another project's AV-000 drawing file.
>Launches #The Device Cloning dialog, as if the user clicked <span class=cmdDialogButton>From Another Drawing</span>.

<span class=cmdDialogButton>FootNotes</span>
>Edit the footnotes for the device legend table.
>Launches #The Devices Footnote editor.


<span class=cmdDialogButton>Edit Listing</span>
>Edit the currently selected device's device information.
>Launches #The Device Details dialog.

<span class=cmdDialogButton>OK</span>
>Accept the changes made to the device definitions, and save them back to the AV-000 drawing.
>If you are currently in the AV-000 drawing, you will need to manually save the drawing after making changes.
>An alert is displayed to encourage you to remember.

<span class=cmdDialogButton>Cancel</span>
>Exit the command, discard all changes made to the device definitions, don't save them back to the AV-000 drawing.


---
## The Device Details dialog
![[DeviceManager-Dialog-DeviceDetails.png|Full]] #todo update this dialog screenshot
Displays the complete details for a single device type, and allows you to edit any property.

---
### Device Info 
<span class=cmdDialog>Device Name</span>
> Specify a name for the device.  This is a short name, just enough to differentiate between the devices.

>[!CAUTION] #AutoCAD/LISP/Bug Where does this appear?

---
#### Block Info
<span class=cmdDialog>Tag:</span>
>Provide a short tag for the device type.
>This tag will be applied to the top half of the device block.
>This tag should be short (less than 6 characters), and must be unique among device types in this project.

<span class=cmdDialog>Block Type</span>
>This is where you select the type of block to use:
>- <span class=cmdDialog>Device</span>Most devices will be this type. This device will use a hexagonal device block.
>- <span class=cmdDialog>Ceiling Speaker</span>Use this for ceiling speaker devices. This device will use a circular device block.
>- <span class=cmdDialog>Wall Speaker</span>Use this for wall speaker devices. This device will use a rectangular device block.

---
#### Conduit Info
This displays a list box which details the conduit information for the current device.

<span class=cmdDialogButton>Edit Conduit Info</span>
>Edit the conduit complements for the current device. Launches #The Conduit Info dialog.

---
#### Power Info
This displays a list box which details the power information for the current device.

<span class=cmdDialogButton>Edit Power Info</span>
>Edit the power complements for the current device. Launches #The Power Selector dialog.

<span class=cmdDialog>Load (W)</span>
>Supply a load for the device, in Watts.  This represents the total load for all components at the device. The load will appear in the A/V device index.
---
#### Comm Info
>This displays a list box which details the comm information for the current device.

<span class=cmdDialogButton>Edit Comm Info</span>
>Edit the comm complements for the current device. Launches #The Comm Selector dialog 
---
#### Physical Requirements
This defines the physical requirements on-site for the device.
<span class=cmdDialog>BackBox</span>
>Supply the name/type of backbox required for this device.
#Todo Add the preset button

<span class=cmdDialog>Mounting Height</span>
>Supply the mounting height for the device. Depending on how the mounting height is provided, it will be handled differently during legend creation:
>>- Any simple numerical string will have "MM A.F.F." added to the end.
>>- Any simple numerical string + "MM" will have "A.F.F" added to the end.
>>- Otherwise, the height string will be left alone.

---
#### Description 
Provide a more thorough description of the device, also any extra notes about the device.

---
### Cloning
<span class=cmdDialogButton>Clone Another Listing</span>
>Allows you to copy another device's information into this device's. Launches #The Device Cloning dialog.

---
### Other Standard Buttons
<span class=cmdDialogButton>Save Listing</span>
>Save the changes you made to this device's information, and return to #The Device Manager dialog. Saving a listing only changes it in this editing session.  Cancelling from the main dialog will discard these changes.

<span class=cmdDialogButton>Delete Listing</span>
>Delete the current device's information from the list of devices, and return to #The Device Manager dialog. Deleting a listing only deletes it in this editing session.  Cancelling from the main dialog will discard these changes.

<span class=cmdDialogButton>Cancel</span>
>Exit from this dialog.
>Discard all changes, and return to #The Device Manager dialog.


---
## The Conduit Info dialog
Allows you to add or remove conduits and cables from the current device type.
![[DeviceManager-Dialog-ConduitInfo.png|FloatRight]]

<span class=cmdDialog>Conduits</span>
>Displays the list of conduits and their cables.
>Conduits may be selected here.

<span class=cmdDialogButton>Add</span>
>Add a new conduit to the current device.
>Launches the conduit fill dialog with an empty conduit.

<span class=cmdDialogButton>Edit</span>
>Edit the currently selected conduit.
>Launches the conduit fill dialog with the selected conduit's contents.

<span class=cmdDialogButton>Delete</span>
>Delete the currently selected conduit.

<span class=cmdDialogButton>Clone from another Device</span>
>Clone a conduit from another device's conduit information.
>Launches the conduit cloning dialog.

<span class=cmdDialogButton>OK</span>
>Accept the changes made to the device's conduit list, store them back to the current device's info, and return to the device details.

<span class=cmdDialogButton>Cancel</span>
>Discard any changes to the device's conduit list, and return to the device details dialog.

---
## The Conduit Fill dialog			
Allows you to add or remove cables, and set the conduit size, of a specific conduit for a device type.
#todo This looks a lot like the functionality of the basic ConduitFill command, this looks like Unify ConduitFill, also share this information in some way
![[DeviceManager-Dialog-ConduitFill.png|FloatRight]]

<span class=cmdDialog>Cable Types</span>
>Lists all available cable types.

<span class=cmdDialogButton>+</span> & <span class=cmdDialogButton>+ Plenum</span>					
>Adds 1 of the currently selected cable type to the "Conduit Contents" list. If the selected cable type is available in plenum, the <span class=cmdDialogButton>+ Plenum</span> button will be available.

<span class=cmdDialog>Conduit Contents</span>				
>Lists the contents of the current conduit.

<span class=cmdDialogButton>-</span>			
>Remove 1 of the currently selected cable type from the "Conduit Contents" list.

<span class=cmdDialogButton>Clear</span>				
>Empty the "Conduit Contents" list.

<span class=cmdDialog>System</span>
>It may be necessary to define conduits as belonging to "Systems", allowing the contractor who is pulling the cable to group cable by systems to reduce the number of conduits used.
>If you provide a system in the edit box, it will appear as part of the conduit labels that will be generated later.

<span class=cmdDialog>Conduit Size</span>				
>Once you are satisfied with the contents and settings, select your desired conduit size by clicking on the specific size button.
>As you add cables to the current conduit, the fill ratios will update next to the buttons, and buttons will become deactivated as they become too full.

<span class=cmdDialogButton>Cancel</span>				
>Discard any changes made to the conduit, and return to the conduit info dialog.

---
## The Conduit Cloning dialog			
>Displays the list of devices in the current project, and allows you to select a conduit from a device to clone it into the current device.
![[DeviceManager-Dialog-ConduitCloning.png|FloatRight]]

<span class=cmdDialog>Devices</span>
>Displays a list of all devices in the current project.

<span class=cmdDialog>Conduit Info</span>			
>Displays the list of conduits and their contents for the currently selected device.

<span class=cmdDialogButton>OK</span>				
>Clone the currently selected conduit into the current device.
>Return to the conduit info dialog

<span class=cmdDialogButton>Cancel</span>				
>Return to the conduit info dialog without cloning any conduits.

---
## The Power Selector dialog
![[DeviceManager-Dialog-PowerSelector.png|FloatRight]]Allows you to specify power requirements for the current device.

<span class=cmdDialog>Power</span>				
>Displays the list of available power requirements.
>Provide a count for each individual option.
>You can use the <span class=cmdDialogButton>+</span> & <span class=cmdDialogButton>-</span> to increment or decrement the count for any individual item.

<span class=cmdDialogButton>OK</span>				
>Accept the changes, update the device with the new power settings, and return to the device details dialog.

<span class=cmdDialogButton>Cancel</span>				
>Discard any changes, and return to the device details dialog.

---
## The Comm Selector dialog			
![[DeviceManager-Dialog-CommSelector.png|FloatRight]]Allows you to specify comm requirements for the current device.

<span class=cmdDialog>Comm</span>
>Displays the list of available comm requirements. Provide a count for each individual option. You can use the <span class=cmdDialogButton>+</span> & <span class=cmdDialogButton>-</span> to increment or decrement the count for any individual item.

<span class=cmdDialogButton>OK</span>
>Accept the changes, update the device with the new comm settings, and return to the device details dialog.

<span class=cmdDialogButton>Cancel</span>
>Discard any changes, and return to the device details dialog.

---
## The Device Cloning dialog
![[DeviceManager-Dialog-DeviceCloning.png|FloatRight]]Displayed when importing devices from another drawing, or cloning individual device information within a single drawing.

<span class=cmdDialog>Devices</span>
>Displays a list of all current device definitions in the current drawing, or from another drawing.


<span class=cmdDialog>Device Info</span>
>Displays the device information for the device currently selected in the <span class=cmdDialog>Devices</span> listbox.


<span class=cmdDialogButton>From Another Drawing</span>
>Clicking this button will display a file selection dialog.
>Select another AV-000 drawing file containing device definitions, and that drawing's device definitions will be dumped into the <span class=cmdDialog>Devices</span> listbox.



<span class=cmdDialogButton>OK</span>
>Importing
>>Copy the selected devices into the current drawing's device definitions, and return to the main DeviceManager dialog.
>
>Individual Cloning
>>Copy the selected device's information into the current device's information, and return to the [[#The Device Details dialog|device details dilaog.

<span class=cmdDialogButton>Cancel</span>				
>Discard any changes, and return to the main DeviceManager dialog, or the device details dialog.

---
## The Devices Footnote editor			
It may be desired to add footnotes to the device legend.
These footnotes will be created beneath the table during UpdateLegends.
![[DeviceManager-Dialog-DeviceFootnoteEditor.png|FloatRight]]

<span class=cmdDialog>FootNotes</span>
>Displays a list of all footnotes in the current drawing.

<span class=cmdDialogButton>Up</span>
>Move the currently selected footnote up in the list.

<span class=cmdDialogButton>Down</span>
>Move the currently selected footnote down in the list.

<span class=cmdDialogButton>Add</span>
>Add a new footnote to the list.
>Launches the #The Device Footnote editor device footnote editor blank.

<span class=cmdDialogButton>Edit</span>
>Edit the currently selected footnote. Launches the device footnote editor with the current footnote's information.

<span class=cmdDialogButton>Delete</span>
>Delete the currently selected footnote from the list.

<span class=cmdDialogButton>OK</span>
>Save any changes to the footnotes, and return to the main device manager dialog.


<span class=cmdDialogButton>Cancel</span>				
>Discard any changes to the footnotes, and return to the main DeviceManager dialog.


---
## The Device Footnote editor			
Individual footnotes are edited here.
![[DeviceManager-Dialog-FootnoteEditor.png|FloatRight]]

<span class=cmdDialog>Number:</span>
>Each footnote is composed of a "Number" and a "Note".
>The "Number" is an index by which this note can be refered to in individual device notes.

<span class=cmdDialog>Note:</span>
>Each footnote is composed of a "Number" and a "Note".
>The "Note" is the wordy bit that says things.

<span class=cmdDialogButton>OK</span>
>Save any changes to the footnote, and return to the devices footnote editor.

<span class=cmdDialogButton>Cancel</span>
>Discard any changes to the footnote, and return to the devices footnote editor.


---
# Commands that use DeviceManager definitions		

`= this.file.mtime`

The following commands utilize the DeviceManager definitions,
and cannot be run unless there are device definitions in the project's AV-000 - General drawing:

- PutDevice ![[PutDevice Command#^5f2ed0]]
- SpkrPlan ![[SpkrPlan Command#^10441f]]
- UpdateDevices ![[UpdateDevices Command#^92cc5e]]
- ChangeDeviceSettings ![[ChangeDeviceSettings Command#^cbcf2c]]
- MakeRiserFromFloorplans ![[MakeRiserFromFloorplans Command#^a6a913]]
- ConduitFillFromDev ![[ConduitFillFromDev Command#^a7dd3e]]
- UpdateConduitLabels ![[UpdateConduitLabels Command#^2245b6]]
- ChangeConduitLabelSettings ![[ChangeConduitLabelSettings Command#^75b299]]
- UpdateLegends ![[UpdateLegends Command#^b63c41]]
- DevTable ![[DevTable Command#^146717]]
---

---

# DeviceZoomPalette Command


# DeviceZoomPalette
`= this.blurb `



More documentation of the DeviceZoomPalette Command


---

# DeviceZoomToer Command


# DeviceZoomToer
`= this.blurb `



More documentation of the DeviceZoomToer Command


---

# DevLink Command


# DevLink
Link 2 device blocks with an arc segment

Designed for drawing connections between ceiling speakers.
Also planned to draw an arrow at the end of a segment, if desired.

---
## Procedure
![[DevLink-Results.png|FloatRight]]

<span class=cmdPrompt>Select a device:</span>
>Select a device block.

<span class=cmdPrompt>Select another device to link or [Arrow]:</span>
>Select another device block, and an arc will be created connecting the two blocks.

<span class=cmdPrompt>Arrow</span>
>Creates an arrow on the end of an arc segment. Also creates an MText entity next to the arrow, and activates the text editor interface. If you press <span class=keyboardKey>Enter</span> without providing a label, the MText entity will be deleted.



The arc which is created is simply a polyline segment on the layer "AVG_Wires".
It can be deleted, moved, copied, whatever you want.
It isn't actually linked to the device blocks in any meaningful way.


---

# DevManReplaceWB Command


# DevManReplaceWB
`= this.blurb `



More documentation of the DevManReplaceWB Command


---

# DevTable Command


# DevTable
Create a small device table ^146717



## Use
		DevTable will automatically create a small device legend,
		for use on individual drawings,
		based upon the settings for every device in the DeviceManager definition.
		



## Procedure
		<span class=cmdPrompt>Specify insertion point:</span> - Specify a location for the device table.
		The placed table block may be manipulated as any normal block, so it may be moved, copied, scaled, rotated, etc. as needed.


---

# DipSwitchEdit Command


# DipSwitchEdit
Edit the current settings of a dipswitch block



## Use
		After creation, a dipswitch block can be edited using the DipSwitchEdit command.



## Procedure
		<span class=cmdPrompt>Select a dipswitch block to edit:</span> Select an existing dipswitch block to edit.
		![[DipSwitchEditDialog.png|FloatRight]]
		Upon selecting a dipswitch block, the edit dialog will appear.  Set the dipswitch settings.
		Upon clicking <span class=cmdDialogButton>OK</span>, if needed, a new block is created and the existing block will be replaced.
		The dipswitch block naming standard follows that from DipSwitchMake.
		
		The labels for each port and the labels for "ON" and "OFF" cannot be changed at this point.  These labels can only be changed in the DipSwitchMake dialog.
		


---

# DipswitchMake Command


# DipswitchMake
Create dipswitch block



## Use
		You may need to specify dipswitch settings for specific pieces of gear.
		DipswitchMake allows for the creation of a dipswitch detail, and allows you to set the switch positions.



## Procedure
		
			- Supply a name for the detail, and specify how many ports or switches you need
			- Set the switch positions, and customize labelling
			- Place the dipswitch block in your drawing
		
		
		
		### Supply a name for the detail, and specify how many ports or switches you need
				![[DipSwitchMakeDialog1.png|FloatRight]]
				Supply a name, and specify how many ports you require.
				The name will appear above the dipswitch block, and will be used in the generated block name.
				
		
		
		### Set the switch positions, and customize labelling
				![[DipSwitchMakeDialog2.png|FloatRight]]
				After the name and number of ports have been specified, you will be presented with a slightly different version of the DipSwitchEdit dialog.
				Here, you can change the labels for each port and the labels for "ON" and "OFF".  These labels can only be changed in this dialog.
				If the dipswitch block is copied, and edited, it will keep the same label options as the parent block.
				The dipswitch settings can also be changed from this dialog.
				Upon clicking <span class=cmdDialogButton>OK</span>, you will proceed to placing the block.
		
		
		### Place the dipswitch block in your drawing
				![[DipSwitchBlock.png|FloatRight]]
				The block will be created, and you will be asked to place it into the drawing.
				The block will be named "WB - DipSwitch - NAME-P-BIT", where NAME is the provided name, P is the number of ports, and BIT is a bitcode translation of the dipswitch settings.
				The block created with the dialog above is called "WB - DipSwitch - CTX-8000-8-100".
		
		
		You will likely need to edit the dipswitch blocks.


---

# Direct Command


# Direct
Open this drawing's folder in windows explorer



## Use
		It can be super helpful to have the current drawing's folder open in windows explorer.



## Procedure
		Opens a windows explorer window looking at the folder in which the current drawing is saved.
		See also, PDFDirect


---

# DivisionOfResponsibility Command


# DivisionOfResponsibility
Create, edit, or update a Division of Responsibilities table block



## Procedure
	DivisionOfResponsibility manages the division of various project-related responsibilities,
	and creates a table displaying those responsibilities.  This should only ever be run from the "AV-000*" drawing file.
	These responsibilities are managed in a series of dialogs:
		
			- Manage the overall list of devices in the {{headerLink(text:Division of Responsibilities dialog|id:divrespdlg)}}
			- Edit individual items in the {{headerLink(text:Edit Item of Work dialog|id:divitemdlg)}}
			- Import items from the source database in the {{headerLink(text:Division Import dialog|id:divimportdlg)}}
		
	


### The Division of Responsibilities dialog
		![[DivisionOfResponsibility-Dialog.png|FloatRight]]
		Displays a list of all Items of work for the current project, allowing you to change the order, add, import, edit or delete individual items,
		or change the column headings.

		<span class=cmdDialog>Item of Work</span>
				Displays a list of all Items of Work for the current project.
		

		<span class=cmdDialog>AV Contractor</span> / <span class=cmdDialog>Electrical Contractor</span> / <span class=cmdDialog>General Contractor</span> / <span class=cmdDialog>Client</span>
				Each individual column's header may be overridden.
				Supply custom column header text in the field provided,
				and that custom header will be used in the DoR table.
				Internal dialog headers may still use the generic name.
		

		<span class=cmdDialogButton>Use</span>
				Click this button to toggle whether the currently selected items will be used in the generated DoR table block.
				
		
				
		<span class=cmdDialogButton>Import from Source</span>
				Click this button to import items of work from the DoR source file.
				Launches the {{headerLink(text:Division Import dialog|id:divimportdlg)}}.
		

		<span class=cmdDialogButton>New Item</span>
				Click this button to create a new item of work.
				Launches the {{headerLink(text:Edit Item of Work dialog|id:divitemdlg)}} empty.
		
		
		<span class=cmdDialogButton>Clone Item</span>
				Click this button to create a new item of work, duplicating the responsibilities of the selected item of work, 
				and launches the {{headerLink(text:Edit Item of Work dialog|id:divitemdlg)}} with the new item's information filled in.
				You will need to provide a name for the new item of work.
		
		
		<span class=cmdDialogButton>Add Blank Row</span>
				Click this button to add a blank row below the currently selected row.
				This will be rendered on the generated DoR table block as an empty row with no text.
				
		

		<span class=cmdDialogButton>Edit Item</span>
				Click this button to edit the currently selected item of work.
				Launches the {{headerLink(text:Edit Item of Work dialog|id:divitemdlg)}} with the current item's information filled in.
				Double-clicking an item in the <span class=cmdDialog>Item of Work</span> listbox will also launch the item editor.
				
		

		<span class=cmdDialogButton>Delete Item</span>
				Click this button to delete the currently selected item of work from the list.
				The item will be removed from the list, and won't appear in the DoR table.
				Items can be retrieved using <span class=cmdDialogButton>Import from Source</span>.
		

		<span class=cmdDialogButton>Export to CSV</span>
				Exports the current division of responsibilities table information as currently displayed in the dialog,
				to a text file in tab-delimited format, ready to be pasted into an excel spreadsheet.
		

		<span class=cmdDialogButton>Move Up</span> / <span class=cmdDialogButton>Move Down</span>
				Move the currently selected item of work up or down in the list.
				This affects the order of the created DoR table.
		

		<span class=cmdDialogButton>OK</span>
				Accept any changes made to the division of responsibilities,
				save the changes to the modelspace of the current drawing,
				and update the DoR table block.
				
		

		<span class=cmdDialogButton>Cancel</span>
				Discard any changes made to the division of responsibilities,
				and exit the command.
		


### The Edit Item of Work dialog
		![[DivisionOfResponsibility-EditItem-Dialog.png|FloatRight]]
		An individual Item of Work's information is edited in the Edit Item of Work dialog.
		New items are also defined here.
		

		<span class=cmdDialog>Item of Work</span>Provide a short description of the Item of Work.  This should be unique for each item.
		

		<span class=cmdDialog>AV Contractor</span> / <span class=cmdDialog>Electrical Contractor</span> / <span class=cmdDialog>General Contractor</span> / <span class=cmdDialog>Client</span>
				Each division may be responsible for some part of the Item of Work:
					<span class=cmdDialog>Provide (All)</span>This division is entirely responsible for the Item of Work.
					

					<span class=cmdDialog>Supply</span>Provide the required equipment or accessories for the Item of Work.
					

					<span class=cmdDialog>Install</span>Physically install the required equipment or accessories for the Item of Work.
					

					<span class=cmdDialog>Terminate</span>Perform the electrical or A/V terminations at the equipment or accessories for the Item of Work.
					

					<span class=cmdDialog>Commission</span>Test and troubleshoot the equipment or accessories for the Item of Work.
					
					
				Specify the responsibilities for each division.
				Note that the "Client" column will only ever be created if the "Client" is either assigned a responsibility, or a Notes override provided,
				on at least 1 Item of Work.

				<span class=cmdDialog>Notes</span>Provide any custom notes for the Item of Work.
					By default, the notes will be constructed from the selections of responsibilities,
					unless you provide notes here.
				
		

		<span class=cmdDialogButton>OK</span>Accept any changes to the Item of Work, save its changes to the list, and return to the {{headerLink(text:Division of Responsibilities dialog|id:divrespdlg)}}
		

		<span class=cmdDialogButton>Cancel</span>Discard any changes to the Item of Work, return to the {{headerLink(text:Division of Responsibilities dialog|id:divrespdlg)}}
		


### The Division Import dialog
		![[DivisionOfResposibility-Import-Dialog.png|FloatRight]]
		<span class=cmdDialog>Items of Work</span>Displays a list of all Items of Work found in the source which are not already part of this drawing's Division or Responsibilities,
			and allows you to import them into this drawing.
			Multiple items may be selected at any time.
			
		

		<span class=cmdDialogButton>Import Selection</span>Import the currently selected Items of Work from the source, and return to the {{headerLink(text:Division of Responsibilities dialog|id:divrespdlg)}}.
		
		
		<span class=cmdDialogButton>Cancel</span>Do not import the any Items of Work from the source, and return to the {{headerLink(text:Division of Responsibilities dialog|id:divrespdlg)}}.
		


### Results
		![[DivisionOfResponsibility-Results.png|FloatRight]]
		Upon accepting the Division of Responsibilities in the {{headerLink(text:Division of Responsibilities dialog|id:divrespdlg)}},
		the DoR table block will automatically be updated, or you will be asked to place the block if it isn't already in modelspace.


---

# DNameFix Command


# DNameFix
Make the drawing name the same as the current tab name



## Use
		The drawing number on a titleblock should match the layout's name.



## Procedure
		Instantly makes the drawing number in the titleblock on the current layout tab match the name of the current layout tab.
		Similar, but kinda opposite to TabNameFix.
		
		![[DrawingNumberOnLayoutTab.png|FloatLeft]]
		![[DrawingNumberOnTitleBlock.png|FloatRight]]


---

# DoPlot Command


# DoPlot
Set a collection of layers to plot



## Use
		It may be useful to be able to set a selected object's layer's plot setting ON.



## Procedure
		<span class=cmdPrompt>Select objects whose layer you do want to plot:</span>
		<span class=cmdPrompt>Select objects:</span> - Select the object(s) whose layer's plot setting you would like turned on.  
		If there is an active selection at the start of this command,
		that selection will be used instead of asking the user for a new selection.
		
		Regardless of how the selection is obtained, each selected object's layer's plot setting will be turned on.
		
		
		Opposite of the command NoPlot
		Tangentially similar to the command SwapPlot


---

# DumpConduitInfo Command


# DumpConduitInfo
Export just the conduit information from the device definitions



## Use
		You may find a report on the conduits and contents by device type to be a useful tool.



## Procedure
		Compiles all conduit information for all devices defined in DeviceManager,
		and exports it to a plain-text document.
		
		{{note(text:Probably eventually useless when CablePullSchedule works.)}}


---

# DumpLabels Command


# DumpLabels
Dump labels into excel spreadsheets



{{warning(text:This tool requires Micosoft Excel in order to operate properly.)}}


## Procedure
	![[DumpLabels-ModeDialog.png|FloatRight]]
	DumpLabels allows for the extraction of wire labels from a functional drawing, into one or more excel spreadsheets.
		
			- Select the dump labels mode, {{headerLink(text:Grouped|id:dumplabelsgrouped)}} or {{headerLink(text:Simple|id:dumplabelssimple)}}
			- Select the labels you would like to export
		
	




### Grouped
		The Grouped DumpLabels mode allows the user to select some labels, 
			and export the labels to a number of spreadsheets, based upon the labeled cable's endpoint locations.
			
		First, you will select the labels that you want exported, then the dialog will appear.
			
		### The Grouped DumpLabels dialog
				![[DumpLabels-eXtremeOptionsDialog.png|FloatRight]]
				
				<span class=cmdDialog>Project Name:</span>Provide the project name.
							The value provided here will be placed in a specific cell in the spreadsheet,
							which will be placed into the header of the generated label sheets.
							Always preview printing of labels.  This value, if too long, can wrap down into the labels, which sucks.
							By default, this value will be extracted from the values set by SetProject.
				
				
				<span class=cmdDialog>File Name Base:</span>Provide a base name for the excel files which will be generated.
								This field will already be filled in with "Labels - [DATE]", where [DATE] is the current date.
								You can change this to whatever you want, but you will get a warning about file overwriting if the value provided here generates a filename which already exists.
				
				
				<span class=cmdDialog>Rack</span>The selected wire labels will be analyzed to find "From" and "To" devices. 
								The list of devices will be displayed in this popup list, allowing you to select one as the "Rack".
								
				
				
				<span class=cmdDialog>Export Options</span>Use the checkboxes to select what labels you want to export.
								There is a preview of the generated file names for each category.
					
						<span class=cmdDialog>Rack-Rack</span>Refers to cables which only exist in the rack location.
										These cables do not go to other locations.
									2 copies of the generated sheet should be printed for the rack technician.
						
						
						<span class=cmdDialog>Rack-Field</span>Refers to cables which are pulled from the rack to a different location.
									2 copies of the generated sheet should be printed, one for the rack technician, one for the field technician.
						
						
						<span class=cmdDialog>Field</span>Refers to cables which don't go to the rack location.
									2 copies of the generated sheet should be printed for the field technician.
						
						
						<span class=cmdDialog>Loose</span>Refers to cables which didn't have associations to 2 devices in the functional drawing, but were still labeled.
									2 copies of the generated sheet should be printed, and sorted out on-site.
						
				
					
				<span class=cmdDialogButton>OK</span>Accept the settings on the dialog, and proceed to the export process.
				
			
				<span class=cmdDialogButton>Cancel</span>Exit the DumpLabels dialog without exporting any labels.
				
									
		




### Simple		
		The Simple DumpLabels mode allows the user to select some labels, 
		and one of each label string will all be exported to the same spreadsheet without doing any further analysis on the labels or their placements in the drawings.
		
		### The Simple DumpLabels dialog
				![[DumpLabelsDialog.png|FloatRight]]
				Displays a dialog, where you specify some file settings:
				
				<span class=cmdDialog>Project Name:</span>Provide the project name.
							The value provided here will be placed in a specific cell in the spreadsheet,
							which will be placed into the header of the generated label sheets.
							Always preview printing of labels.  This value, if too long, can wrap down into the labels, which sucks.
							By default, this value will be extracted from the values set by SetProject.
				
				
				<span class=cmdDialog>File Name:</span>The labels file will be created from a template file, and stored in the same folder as the current drawing.
								Provide the file name in this field.
								{{devNote(text:The file should probably be put in the "Labels" folder in the current drawing's folder.)}}
				
				
				<span class=cmdDialog>Label Selection</span>It may not be desirable to export all labels every time.
								This setting allows you to choose how the export will work.
				
				
				<span class=cmdDialogButton>OK</span>Accept the settings on the dialog, and proceed to the export process.
				
				
				<span class=cmdDialogButton>Cancel</span>Exit the DumpLabels dialog without exporting any labels.
				
		
		
		If the Label Selection mode in the Simple dialog is "Some", you will now be presented with the following prompt:
		<span class=cmdPrompt>Select Objects:</span>, you can select whole frames, or everything by typing "All" at the prompt.
		Otherwise, all labels will be selected.
		
		
		At this point, all label values will be exported to an excel spreadsheet, saved in the drawing folder, and opened for viewing.


---

# DuplicateLamacoidCuttingGeometry Command


# DuplicateLamacoidCuttingGeometry
`= this.blurb `



More documentation of the DuplicateLamacoidCuttingGeometry Command


---

# DwgNumSwap Command


# DwgNumSwap
Swap Dwg numbers in a functional drawing.  Change numbers in funcframes, bubbles, layout names



Occasionally, it may be necessary to rename or renumber drawings.
There are a number of locations in a drawing which will need to be changed,
in order that everything track together.
A find & replace ought to work, but can't affect layout tab names.


![[Bubble.png|FloatLeft]]
![[DrawingNumberOnFuncFrame.png|FloatLeft]]
![[DrawingNumberOnLayoutTab.png|FloatLeft]]
![[DrawingNumberOnTitleBlock.png|FloatLeft]]


## The DwgNumSwap dialog

	<dl>
		<dt><span class=cmdDialog>Old Drawing Number</span></dt>
		<dd>Provide an existing drawing number.
		This drawing number should be in the format "AV-###",
		and should exist at least somewhere in the drawing.
		</dd>

		<dt><span class=cmdDialog>New Drawing Number</span></dt>
		<dd>Provide a new drawing number.
		This drawing number should be in the format "AV-###",
		and should ideally not exist anywhere in the drawing.
		</dd>

		<dt><span class=cmdDialogButton>OK</span></dt>
		<dd>Accept the values provided, and perform a replacement in the following locations:
			
				- TitleBlocks
				- Layout tabs
				- Functional frames
				- Bubbles
			
		</dd>
	</dl>


---

# EditLayerKeys Command


# EditLayerKeys
Edit the specific keys for layers, or add a new layer



Displays a list of all Aligned Vision Group layers and their key name, allowing the user to select a layer and change it's key name.
![[LayerSelect.png|FloatLeft]]
All layers that may be used by the Aligned Vision Group AutoCAD system must be "known about" by the code.
Each layer has it's name, colour, linetype, plot-style, and other settings, along with a key name, stored in a specific AutoCAD dwg file.


---

# EditMicArray Command


# EditMicArray
`= this.blurb `



More documentation of the EditMicArray Command


---

# EditPlanRoomInfo Command


# EditPlanRoomInfo
Edit a floorplan room boundary definition's information



## Procedure

	
		- Select a room boundary definition block
		- Change or accept the current room information
		- Place the room information box
	



## Select a room boundary definition block
Seriously, just select one.  With the cursor.  And your mouse.  It's really that easy.

## Specify the room information
![[MakePlanRoom-Dialog.png|FloatRight]]

	The room information is entered via the "Plan Room Information" dialog.
	The room's existing information will be filled in on the dialog,
	so if you're just moving the info box, you can simply accept the values in this dialog.

	<dl>
		<dt><span class=cmdDialog>Floor Name/Number</span></dt>
		<dd>Enter the name/number of the floor.
		This is the floor on which the room is found.
		A single floorplan drawing may contain multiple floor's geometry.</dd>
		<dd>The floor name/number will be used in other places,
		EXACTLY AS ENTERED HERE, so you may want to carefully consider floor naming.</dd>

		<dt><span class=cmdDialog>Room Name</span></dt>
		<dd>Enter the name of the room.</dd>

		<dt><span class=cmdDialog>Room Number</span></dt>
		<dd>Enter the room number.  This can contain any character, not just numbers.</dd>
	</dl>



The Floor Name/Number, Room Name, and Room Number will be combined to create a block name for the room boundary, in the following format:


	<span style="margin-left: 4em;">"AVG_ROOM_[Floor]~[RoomName]~[RoomNum]"</span>


Room boundary blocks must be named uniquely, so if the entered information creates a block name which already exists,
an alert will be shown to tell you as much.


The Room Name and Room Number will be combined during the riser creation process in the following format:

<span style="margin-left: 4em;">"ROOMNAME [ROOMNUMBER]"</span>
This will be used to label the room on the riser drawing.



## Place the room information box

<dl>
	<dt><span class=cmdPrompt>Specify a point for the note or [Previous]:</span></dt>
	<dd>Specify a new location for the room's information box,
	or press <span class=cmdPrompt>Previous</span> to accept the existing information box location.</dd>

	<dd>You can place this box within the boundary of the room, or outside.
	If you place the box outside of the room boundary, a line will be created to link them together.
	</dd>
</dl>


---

# EditPlanRoomShape Command


# EditPlanRoomShape
Change the shape of an existing PlanRoom boundary



## Procedure

	
		- Select a room boundary definition block
		- Edit the room vertices
	


## Select a room boundary definition block
Seriously, just select one.  With the cursor.  And your mouse.  It's really that easy.

## Edit the Room Vertices

	Upon selecting a room boundary block, the first vertex in the boundary will be marked,
	and you will be presented with the Vertex Editing Options:
	<dl>
		<dt><span class=cmdPrompt>Enter a vertex editing option: [Next/Previous/Delete/Insert/Move/End] <N>:</span></dt>
		<dd>
			<dl>
				<dt><span class=cmdPrompt>Next</span></dt>
				<dd>Move to the next vertex in the room boundary.</dd>

				<dt><span class=cmdPrompt>Previous</span></dt>
				<dd>Move to the previous vertex in the room boundary.</dd>

				<dt><span class=cmdPrompt>Delete</span></dt>
				<dd>Deletes the currently selected point from the room boundary.</dd>

				<dt><span class=cmdPrompt>Insert</span></dt>
				<dd>You will specify a new point, and it will be added to the room boundary after the currently selected point.</dd>

				<dt><span class=cmdPrompt>Move</span></dt>
				<dd>You will specify a new point, and the currently selected point will be moved to that new location.</dd>

				<dt><span class=cmdPrompt>End</span></dt>
				<dd>Stop editing the room.  Exit the command.</dd>
			</dl>
		</dd>
	</dl>


---

# EditTermStrip Command


# EditTermStrip
`= this.blurb `



More documentation of the EditTermStrip Command


---

# EQ Command


# EQ
`= this.blurb `



More documentation of the EQ Command


---

# ExportBeamFormSettings Command


# ExportBeamFormSettings
`= this.blurb `



More documentation of the ExportBeamFormSettings Command


---

# FabNotes Command


# FabNotes
`= this.blurb `



More documentation of the FabNotes Command


---

# FakeText Command


# FakeText
Create fake text as if it were real text objects



Create text string as polylines that look like txt.shx,
to avoid dependencies upon text styles.


---

# FakeTextCycle Command


# FakeTextCycle
Create fake texts, but with incrementing contents



Create text characters as polylines that look like txt.shx,
to avoid dependencies upon text styles,
this time, with cycling through the alphabet.  woot.


---

# FiberBreakout Command


# FiberBreakout
Create a labeled fiber breakout




---

# FileRenamer Command


# FileRenamer
`= this.blurb `



More documentation of the FileRenamer Command


---

# FindBadFuncStuff Command


# FindBadFuncStuff
Locate and mark all functional blocks and bubble blocks that are \"Off the grid\"



## Use
		All functional blocks, bubbles, and cables should be placed onto a grid point.
		This ensures that all functional elements will line up no matter what.
		It also greatly reduces the amount of uncertainty, and therefore fuzzy code required to decide that a cable hits a specific piece of gear, for example.
		
		
		{{note(text:If you use PutGear, Bubbler and the built-in bubbling commands in SingleCable & MultiCable, no functional elements should ever be off the grid.	Stretching, moving, and copying elements is another likely source of off-the-grid-ness, and can be avoided by ensuring that GridSnap <span class=keyboardKey>F9</span> is on at all times when dealing with functional elements.)}}



## Procedure
		![[FindBadFuncStuff.png|FloatRight]]
		FindBadFuncStuff will locate all functional blocks and bubbles which are currently not on a grid point, and mark them with revclouds.  The revclouds will be created on the layer "AVG_BadGearCheck".
		You probably want to fix the gear.
		


---

# FindBadScaledBlocks Command


# FindBadScaledBlocks
Locate and mark all functional blocks, bubbles, and devices which are not scaled uniformly



## Use
		When analysing functional drawings, and specifically when associating device blocks to location boxes and the functional gear within,
		AutoCAD must figure out what objects intersect with what other objects.
		There is a built-in method on all objects in AutoCAD which allows them to report this information programatically,
		however, if the object is a block, and it's been scaled non-uniformly (scaleX != scaleY != scaleZ), this method crashes, and the analysis fails.
		For this reason, device blocks, functional gear, and bubbles which have been scaled non-uniformly need to be found and fixed.
		{{note(text:Mirroring a block will cause it to become non-uniformly scaled.)}}



## Procedure
		<span class=cmdPrompt>Select objects to check for bad scaling:</span>
		<span class=cmdPrompt>Select objects:</span> Select the objects you want to check, or type "All".
		![[FindBadScaledBlocks.png|FloatRight]]
		All non-uniformly scaled blocks will be encircled with a revcloud on the layer "AVG_BadGearCheck".
		You probably want to fix the blocks.


---

# FindBrokenCables Command


# FindBrokenCables
Find smart cables that go through bubbles, but whose partner has been deleted



## Use
		Functional cables which have traversed a functional reference bubble are composed of two separate polyline objects.
		If one of those polylines is deleted, the other polyline is left with an association to a deleted object, and that cable is considered "broken", and will not label properly.
		
		The command FindBrokenCables allows the user to find and mark all "broken" cables.



## Procedure
		![[FindBrokenCablesDialog.png|FloatLeft]]
		![[FindBrokenCablesResult.png|FloatRight]]
		FindBrokenCables will report on the number of broken cables which were located in the current drawing.
		The broken cables will be outlined with a polyline on the layer "AVG_BadGearCheck".  All objects on 
		You probably want to fix the broken cables.



---

# FindOldGear Command


# FindOldGear
`= this.blurb `



More documentation of the FindOldGear Command


---

# FindUnassignedConduits Command


# FindUnassignedConduits
`= this.blurb `



More documentation of the FindUnassignedConduits Command


---

# FindUnlabeledCables Command


# FindUnlabeledCables
Find and mark unlabelled cables



## Use
		You may not always know exactly where unlabeled cables are in your drawing.
		In a large drawing, especially, this can be problematic, and lead to a lot of wasted time.
		FindUnlabeledCables simplifies the process of locating these cables.



## Procedure
		![[FindUnlabeledCables.png|FloatRight]]
		The drawing will be immediately scanned to locate any cables which don't have labels associated with them.
		These cables will be marked at the ends with revclouds on the layer "AVG_BadGearCheck".
		
		You probably want to label the cables.


---

# FixBadFuncStuff Command


# FixBadFuncStuff
Fix bad blocks and bubbles which are off the grid



## Use
		All functional blocks, bubbles, and cables should be placed onto a grid point.
		This ensures that all functional elements will line up no matter what.
		It also greatly reduces the amount of uncertainty, and therefore fuzzy code required to decide that a cable hits a specific piece of gear, for example.
		
		
		FixBadFuncStuff will scan and fix any components so that they are on the grid.
		
		{{note(text:If you use PutGear, Bubbler and the built-in bubbling commands in SingleCable & MultiCable, no functional elements should ever be off the grid.	Stretching, moving, and copying elements is another likely source of off-the-grid-ness, and can be avoided by ensuring that GridSnap <span class=keyboardKey>F9</span> is on at all times when dealing with functional elements.)}}



## Procedure
		![[FindBadFuncStuff.png|FloatRight]]
		<span class=cmdPrompt>Select Objects:</span> - Select the objects you want scanned and fixed.
		Any functional component not currently on a gridpoint will be moved to the nearest gridpoint.


---

# FixBadScaledBlocks Command


# FixBadScaledBlocks
Locate and fix all functional blocks, bubbles, and devices which are not scaled uniformly



## Use
		When analysing functional drawings, and specifically when associating device blocks to location boxes and the functional gear within,
		AutoCAD must figure out what objects intersect with what other objects.
		There is a built-in method on all objects in AutoCAD which allows them to report this information programatically,
		however, if the object is a block, and it's been scaled non-uniformly (scaleX != scaleY != scaleZ), this method crashes, and the analysis fails.
		For this reason, device blocks, functional gear, and bubbles which have been scaled non-uniformly need to be found and fixed.
		{{note(text:Mirroring a block will cause it to become non-uniformly scaled.)}}



## Procedure
		<span class=cmdPrompt>Select objects:</span> Select the objects you want to fix, or type "All".
		All non-uniformly scaled blocks will have all of their scales set to 1.0.


---

# FixBrokenCable Command


# FixBrokenCable
Allow the user to fix a \"broken\" smart cable that used to go through a bubble, and who's partner has been deleted



## Use
		Functional cables which have traversed a functional reference bubble are composed of two separate polyline objects.
		If one of those polylines is deleted, the other polyline is left with an association to a deleted object, and that cable is considered "broken", and will not label properly.
		
		The command FindBrokenCables allows the user to find and mark all "broken" cables.
		The command FixBrokenCables allows the user to link existing cables together to fix the broken association.
		



## Procedure
		<span class=cmdPrompt>Select the broken cable to fix:</span> Select a broken cable which has lost its link.
		<span class=cmdPrompt>Select the other cable to link:</span> Select another broken cable to link to the first.
		The two selected cables will now be linked, as if they had been drawn together in the first place.


---

# FixBrokenCables Command


# FixBrokenCables
`= this.blurb `



More documentation of the FixBrokenCables Command


---

# FixLabelLinks Command


# FixLabelLinks
`= this.blurb `



More documentation of the FixLabelLinks Command


---

# FlipBubbles Command


# FlipBubbles
`= this.blurb `



More documentation of the FlipBubbles Command


---

# FlipGear Command


# FlipGear
Mirror the connectors in a piece of gear



## Use
		Generally, Aligned Vision Group functional blocks are built with inputs on the left, and outputs on the right.
		It isn't always convenient to have signal flow only from left to right, 
		there are times when it may be more efficient or clear if the signal flow is reversed.
		A good example of this is a touchpanel block, which usually has a single LAN connection drawn as output.
		If you wanted to place that touchpanel on the right side of the drawing, it would be more straightforward to have the LAN connection as input.
		
		FlipGear allows you to swap the connectors from input to output and vice-versa, creating a one-off copy of the block in-place.



## Procedure
		![[FlipGear.png|FloatRight]]
		<span class=cmdPrompt>Select the block to flip:</span> - Select the functional component to flip.
		All connectors in the selected block will be flipped to the other side, and this will be saved as a new block.
		The new block is named "MANU ~ MODEL~Flip", and a small text entity on a non-plot layer is added to the inside of the block.
		The new block isn't pushed to the library.
		If you attempt to flip a flipped block, you will simply get the original block.
		
		Flipped gear blocks cannot be pushed.


---

# Fractions Command


# Fractions
Display the fractions



## Use
		Remembering equivalent fractions and decimals is hard.  Computers love that sort of thing.



## Procedure
		Generates and displays a list of fractions and their equivalent decimal value, from 1/32" to 1" in 1/32" increments.
		
		<table>
			<tr><td>0"</td>			<td>0"</td></tr>
			<tr><td>0.0313"</td>	<td>1/32"</td></tr>
			<tr><td>0.0625"</td>	<td>1/16"</td></tr>
			<tr><td>0.0938"</td>	<td>3/32"</td></tr>
			<tr><td>0.125"</td>		<td>1/8"</td></tr>
			<tr><td>0.1563"</td>	<td>5/32"</td></tr>
			<tr><td>0.1875"</td>	<td>3/16"</td></tr>
			<tr><td>0.2188"</td>	<td>7/32"</td></tr>
			<tr><td>0.25"</td>		<td>1/4"</td></tr>
			<tr><td>0.2813"</td>	<td>9/32"</td></tr>
			<tr><td>0.3125"</td>	<td>5/16"</td></tr>
			<tr><td>0.3438"</td>	<td>11/32"</td></tr>
			<tr><td>0.375"</td>		<td>3/8"</td></tr>
			<tr><td>0.4063"</td>	<td>13/32"</td></tr>
			<tr><td>0.4375"</td>	<td>7/16"</td></tr>
			<tr><td>0.4688"</td>	<td>15/32"</td></tr>
			<tr><td>0.5"</td>		<td>1/2"</td></tr>
			<tr><td>0.5313"</td>	<td>17/32"</td></tr>
			<tr><td>0.5625"</td>	<td>9/16"</td></tr>
			<tr><td>0.5938"</td>	<td>19/32"</td></tr>
			<tr><td>0.625"</td>		<td>5/8"</td></tr>
			<tr><td>0.6563"</td>	<td>21/32"</td></tr>
			<tr><td>0.6875"</td>	<td>11/16"</td></tr>
			<tr><td>0.7188"</td>	<td>23/32"</td></tr>
			<tr><td>0.75"</td>		<td>3/4"</td></tr>
			<tr><td>0.7813"</td>	<td>25/32"</td></tr>
			<tr><td>0.8125"</td>	<td>13/16"</td></tr>
			<tr><td>0.8438"</td>	<td>27/32"</td></tr>
			<tr><td>0.875"</td>		<td>7/8"</td></tr>
			<tr><td>0.9063"</td>	<td>29/32"</td></tr>
			<tr><td>0.9375"</td>	<td>15/16"</td></tr>
			<tr><td>0.9688"</td>	<td>31/32"</td></tr>
			<tr><td>1"</td>			<td>1"</td></tr>
		</table>


---

# FrameDivider Command


# FrameDivider
Divide funcFrames for easy block alignment



While placing functional gear into a drawing,
it can helpful to have some guidelines to go off of.
FrameDivider creates horizontal and vertical guidelines on the layer "AVG_Instructions",
simplifying the process of aligning components.

The created divider lines,
when components are placed against them,
will cause the components to be evenly spaced.

## The FrameDivider dialog
![[FrameDividerDialog.png|FloatRight]]

	<dl>
		<dt><span class=cmdDialog>Rows and Columns</span></dt>
		<dd>
			<dl>
				<dt><span class=cmdDialog># of Rows:</span></dt>
				<dd>Specify the number of rows of divider lines.</dd>

				<dt><span class=cmdDialog># of Cols:</span></dt>
				<dd>Specify the number of columns of divider lines.</dd>
			</dl>
		</dd>

		<dt><span class=cmdDialog>Vertical line placement</span></dt>
		<dd>
			Specifies the horizontal placement of the vertical divider lines relative to the future functional gear.
			Select from one of the following:
			<dl>
				<dt><span class=cmdDialog>Input Connectors</span></dt>
				<dd>Functional gear placed with the insertion point against the vertical lines will be evenly spaced.</dd>

				<dt><span class=cmdDialog>Gear Frames</span></dt>
				<dd>Functional gear placed with the left edge of the frame against vertical lines will be evenly spaced.</dd>

				<dt><span class=cmdDialog>Centered</span></dt>
				<dd>Functional gear placed centered on the vertical lines will be evenly spaced.</dd>
			</dl>
		</dd>
	</dl>


![[FrameDivider.png|FloatRight]]
	


---

# FrameManager Command


# FrameManager
Manage frames and their layouts

## Procedure
FrameManager manages your functional frames and their associated paperspace layout.

### The FrameManager dialog
![[FrameManager-MainDialog.png|FloatRight]]

<span class=cmdDialog>Existing Frames</span>
>Displays a list of all functional frames, and their attribute information. You can select multiple items in this list to edit many at once.

<span class=cmdDialog>DWG #</span>, <span class=cmdDialog>Room Name</span>, <span class=cmdDialog>Room #</span>, <span class=cmdDialog>Dwg Type</span>
>These headers represent the similarly named attributes from the frame.

<span class=cmdDialog>Line 1</span>, <span class=cmdDialog>Line 2</span>, <span class=cmdDialog> Line 3</span>
>Represents the contents of the 3 override attributes. See #Text Override Attributes for more info.

<span class=cmdDialogButton>Add</span>
>Add a new frame to the list.  You will be given the choice of where you would like to add. The following options are available:
- To the right
	- Based on the frame currently selected in the listbox, the next frame will be placed to the right of the right-most frame in this row. The drawing number will be the same, but the suffix will be incremented.
- Upward
	- The next frame will be placed in the left-most position of a new row above the top-most row of frames. The drawing number will be incremented compared to the last row, and the suffix will be set to "a"/"A"

Upon making a choice about next frame placement, you will be presented with the #Frame Info Dialog, with the info of whatever frame was selected inserted into the fields.



<span class=cmdDialogButton>Edit</span>
> Edit the info for the currently selected frames. You may have multiple frames selected in order to edit the info on all of them simultaneously. You will be presented with the #Frame Info Dialog, with the selected frame's information inserted into the fields.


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
Accept the changes made to the frame(s) info, return to the #The FrameManager dialog.


<span class=cmdDialogButton>Cancel</span>
Discard any changes made, return to the #The FrameManager dialog.


---

# FrameViewer Command


# FrameViewer
`= this.blurb `



More documentation of the FrameViewer Command


---

# FreeText Command


# FreeText
Create MText freely in a functional drawing



## Use
		It may be necessary to create text.  I find the text commands to be a little annoying, and remembering text heights sucks a lot.
		FreeText aims to simplify the creation of MText entities in our drawings.


## Procedure
		
			
				- {{headerLink(text:Define the bounding box of the text|id:ftextgetpts)}}
				- {{headerLink(text:Select the justification for the text|id:ftextjust)}}
				- {{headerLink(text:Provide the text|id:ftexttext)}}
			
		

		### Define the bounding box of the text
				You will be presented with the following prompt:
				<span class=cmdPrompt>Specify the text box:</span>
				Pick a rectangle defining the boundary of the text.  Press <span class=keyboardKey>Escape</span> to cancel.
		

		### Select the justification for the text
				![[FreeText-Justification-Dialog.png|FloatRight]]
				Select a justification setting from the dialog.
				Simply click the button that represents your desired justification.

				Press the <span class=cmdDialogButton>Cancel</span> button to cancel from the command.
		

		### Provide the text
				Provide the contents of the text within the text editor interface which will appear.
				Text may be edited as you see fit.
		

		FreeText will create a piece of multi-line text on the layer "AVG_Equip_Text".
		This object can be copied, moved, edited, deleted, and otherwise handled like a normal AutoCAD object,
		because it is.


---

# FreezeAll Command


# FreezeAll
Freeze all layers



## Use
		It may be useful to freeze all layers in a drawing.



## Procedure
		Immediately freezes all layers in the drawing.
		Opposite of the command ThawAll


---

# FullPanelConnectorInventory Command


# FullPanelConnectorInventory
`= this.blurb `



More documentation of the FullPanelConnectorInventory Command


---

# FuncCopy Command


# FuncCopy
Copy and correct functional components





## Use
		Eventually, while drawing functional drawings, you will be tempted to copy components to save yourself time.
		Unfortunately, many of the functional elements are linked to each other in a variety of ways at creation, 
		and using the built-in copy will result in broken functional components.
		FuncCopy allows you to cleanly copy functional components, and have the new components properly linked.


## Procedure
		
			
				- {{headerLink(text:Select the components to be copied|id:funccopyselect)}}
				- {{headerLink(text:Select a base point|id:funccopybase)}}
				- {{headerLink(text:Select new points|id:funccopydest)}}
			
		
		
	### Select the components to be copied
			You will be presented with the following prompt:
				<span class=cmdPrompt>Select objects:</span>
				Select any components from the functional drawing which you would like to copy.
				You will be able to select nearly everything in the drawing, functional frames are excluded from the selection.
			The following special rules are applied to the selection:
				
					- If you select a bubble, the matching bubble will also be selected.
					- If you select a cable which traverses a bubble, the bubble and its sibling will also be selected.
					- If you select the polyline or text of a locBox, the other component will also be selected.
				
			
	
	
	### Select a base point
			You will be presented with the following prompt:
				<span class=cmdPrompt>Specify base point:</span>
				Select a base point.  
				
				
			If you are copying from one frame to another, it's a REALLY good idea to select a corner of a frame, the simplify placement.
	
	
	### Select a new point
			You will be presented with the following prompt:
				<span class=cmdPrompt>Specify second point:</span>
				Select a second point. 

			![[FuncCopy-BadPointWarning.png|FloatRight]]
			The placement of components will be analyzed, and if any of the selected components would land outside of any frame, you will be presented with the following dialog:
			
			
			The objects will be copied from the basepoint to the selected point.
			Keep selecting points to create more copies of the original selection.
	


### What is affected?
		The following are the things that are fixed when using FuncCopy:
			<dl>
				<dt>Bubbles</dt>
				<dd>Bubbles are handled in pairs.  
				Each new bubble pair will have a new bubble letter assigned, and have their internal link corrected.</dd>
				
				<dt>Cables</dt>
				<dd>Cables will have their association to a label removed, so they can be labelled.</dd>
				
				<dt>Cables that traverse bubbles</dt>
				<dd>Cables that traverse bubbles are handled in pairs.
				Each new cable pair will have their internal link corrected, as well as the link to each individual bubble.
				</dd>
				
				<dt>Location boxes</dt>
				<dd>Location box polylines and text will have their internal link corrected.</dd>
				
				<dt>Device blocks</dt>
				<dd>Device blocks will have their ID reset to octothorpe, "#".</dd>
			</dl>				
		


---

# FuncGearInfoToXML Command


# FuncGearInfoToXML
`= this.blurb `



More documentation of the FuncGearInfoToXML Command


---

# FunkyTown Command


# FunkyTown
Play funkytown for the user



## Use
		Any of the following is a valid reason to run FunkyTown:
		
		
			- You feel the need to make a move to a town that's right for you
			- You feel the need to keep moving, keep groovin' with some energy
			- You talk about it, talk about it, talk about it, talk about movin'
		



## Procedure
		The FunkyTown command will launch your web browser, pointing to a specific youtube video.
		
		{{quote(text:Won't you take me to Funkytown?  Won't you take me down to Funkytown?  (Won't you take me to) Funkytown?  Take me, won't you take me?  I wanna go to Funkytown.|
			author:Lipps Inc.)}}
			
		{{quote(
			text:
				That's it!  Yeah, that's the melody to FunkyTown!
				Won't you take me down?  To FunkyTown!|
			author:Towelie
		)}}


---

# GatherABoxNotes Command


# GatherABoxNotes
`= this.blurb `



More documentation of the GatherABoxNotes Command


---

# GatherKnownIssues Command


# GatherKnownIssues
`= this.blurb `



More documentation of the GatherKnownIssues Command


---

# Gauges Command


# Gauges
See metal gauges



## Use
		Remembering the specific thickness of steel or aluminum at a variety of gauges is probably harder than Fractions.





## Procedure
		![[GaugesDialog.png|FloatRight]]
		Displays a dialog detailing metal thicknesses for 3-36 gauge standard steel,
		galvanized steel, and aluminum.
		


---

# GearCount Command


# GearCount
`= this.blurb `



More documentation of the GearCount Command


---

# GearLister Command


# GearLister
List all functional gear blocks found in the current drawing, dump to an Excel file ^5d2c73


## Command Flow
defined in 3001 - GearListerFast.lsp, GearListerFast does this:
```plantuml
:Ensure output settings;
switch (Get Export Mode?)
case ( IP )
  :GearListerForIP;
  kill
case ( Not IP ) 
  :GearListerFast (this);
  :perform a completeFunctionalScan;
  :store the scan in Modelspace;
  :Prep the data;
  :Choose which columns to export;
  :remove all data that doesn't matter;
  :store that in ModelSpace;
  :export to Excel;
  kill
```


- This command performs functions toward similar goals laid out in CompleteFunctionalScan, but not with the completeness, some of the functionality of GearListerForIP is more robust

## Use
	GearLister exports a list of functional gear components, and their location information, from a functional drawing to an excel spreadsheet file.

GearListerSlow

# Old Documentation
See GearListerSlow for the old docs


---

# GearListerForIP Command


# GearListerForIP
`= this.blurb ` ^f1e96e



More documentation of the GearListerForIP Command


---

# GearListerSlow Command


# GearListerSlow
`= this.blurb ` ^42d1a7

## Command Flow

```plantuml
:Ensure output settings;
:GetExportInfoFromDialog (What to export?);
:Get a selection from Equipment and Accessories;
:Reduce the selection for partial blocks;
:Analyze Frame locations;
:Gather LocationBoxes;
:Cycle selectionset, get gear information;
:Store gearList in ModelSpace;
:Prep for output;
:Store that in Modelspace too;
:Export the prepped data to Excel;
```

^20fba2

## Problems with this command
- Uses null - 2024-09-18, and possibly zooming around on the screen to different frames, this is slow
- This command performs functions toward similar goals laid out in CompleteFunctionalScan, but not with the completeness, some of the functionality of GearListerForIP is more robust
- Misses some components in a functional drawing




# Old Documentation
Old Documentation follows:
## Use
	GearLister exports a list of functional gear components, and their location information, from a functional drawing to an excel spreadsheet file.
	


## Procedure
- #Choose which properties you want exported
- #Select the gear whose information you want exported
- #Handle the exported data


### Choose which properties you want exported
A dialog will be displayed.
#### The GearLister export dialog
![[GearLister-Dialog.png|FloatRight]]<span class=cmdDialog>Project</span>
Supply a project name here.  The project name will be used in the header of the generated excel file.
By default, this value will be extracted from the values set by SetProject. ^d9cf84

<span class=cmdDialog>File Type</span>
Supply a "File Type" here.  The file type will be used in the header of the generated excel file.
By default, this value will be "Gear List".

<span class=cmdDialog>Export Mode</span>
Select the desired export mode.  This controls the results from having multiples of the same component in the same location.

<span class=cmdDialog>1 Row per Component</span>
For each functional component selected, a row will be generated in the excel spreadsheet.

<span class=cmdDialog>Counts</span>
If there are multiple instances of a given functional component in the same location,
a single row will be generated with an additional "Count" column listing the number of components.

<span class=cmdDialog>Export Properties</span>
Contains a number of checkboxes. 
Each checkbox represents a property of a functional component, or it's location.

<span class=cmdDialog>Device Type</span>
The device type is extracted from the nearest device block.
See #Device Blocks below.

<span class=cmdDialog>Device ID</span>
The device ID is extracted from the nearest device block.
See #Device Blocks below.


<span class=cmdDialog>Combined</span>
The device type and ID can be combined into a single field in the output.
Check this box to combine the type and ID.


<span class=cmdDialog>Manufacturer</span>
The manufacturer is extracted from the functional gear block.
See #Functional Blocks below.


<span class=cmdDialog>Model</span>
The model is extracted from the functional gear block.
See #Functional Blocks below.


<span class=cmdDialog>Description</span>
The description is extracted from the functional gear block.
See #Functional Blocks below.


<span class=cmdDialog>ID</span>
The ID is extracted from the functional gear block.
See #Functional Blocks below.


<span class=cmdDialog>IP</span>
The IP is extracted from the functional gear block.
See #Functional Blocks below.


<span class=cmdDialog>Room Name</span>
The room name is extracted from frames.
See #Frames below.


<span class=cmdDialog>Room Number</span>
The room name is extracted from frames.
See #Frames below.

<span class=cmdDialog>Location</span>
The location is extracted from Location boxes.
See #Location Boxes below.


<span class=cmdDialog>Dwg Number</span>
The dwg number is extracted from frames.
See #Frames below.



<span class=cmdDialogButton>OK</span>
Accept the current properties selection, and proceed to 
Selection


<span class=cmdDialogButton>Cancel</span>
Exit the GearLister command.

---
### Select the gear whose information you want exported
Select the functional components whose information you want to export.
Your selection will be automatically filtered to only include functional components.

---
### Handle the exported data
Once you've made your selections and pressed <span class=cmdDialogButton>OK</span>, the tool will process the drawing for a moment.
Eventually, AutoCAD will export the gear list to an excel spreadsheet.
All used cells will be formatted as "text" to ensure proper display of device IDs.
Each column will also have a filter applied to it, to facilitate navigation of the data.
You should save this file to your project directory.
		
		![[GearLister-Results.png|Full]]

---



---

# GenerateFrameViews Command


# GenerateFrameViews
`= this.blurb `



More documentation of the GenerateFrameViews Command


---

# GetDevsForFunc Command


# GetDevsForFunc
`= this.blurb `



More documentation of the GetDevsForFunc Command


---

# GetFuncVersions Command


# GetFuncVersions
Get a list of all functional blocks, organized by AutoCAD version of the file



## Use
		Due to file format conflicts, it is occassionally useful to see how many or which functional blocks are of what file format.
		This tool was created when we had a variety of versions of AutoCAD running, and the MakeGear code had not been updated to handle different file versions.
		Functional blocks created in a newer version could not be inserted if using an older version, so this tool was created with the purpose of finding and down-grading blocks.




## Procedure
		![[GetFuncVersions.png|FloatLeft]]
		Upon running GetFuncVersions, the functional block library will be scanned, 
		and a dialog is displayed detailing how many of each file format exist.
		Clicking on any given version button (not "Cancel") will export the list of functional blocks of that version to a plain-text document.


---

# GetInfoForLayout Command


# GetInfoForLayout
Get the info for specific layout



## Use
		Synchronizing the information on functional frames and layouts is annoying.
		GetInfoForLayout makes the info on a layout's titleblock match the proper functional frame.



## Procedure
		![[LayoutInfo.png|FloatLeft]]
		![[FuncFrameInfo.png|floatRight]]
		If run while on a layout for which there is a matching functional frame,
		the current layout's title block will be updated with the information from the frame.
		
		Opposite of the command PushFrameInfoToLayout.


---

# GetTiles Command


# GetTiles
Get tile info from a dcl file



An autolisp dialog is built in a language called "Dialog Control Language", "DCL".
In the dialog file, each dialog element is refered to as a tile, and each tile has a unique "key" by which it can be identified through the autolisp code.
GetTiles allows the user to select a dialog file, and get a list of all the tiles found within that .dcl file, in a plain-text document.


---

# HoleFor Command


# HoleFor
Create a circle as a hole for a screw

## Use
Eventually, you need to draw a hole, in 2D, usually on a panel, that represents a hole for a screw.
**HoleFor** to the rescue!

## Procedure

- #Select the screw type, and the hole type
- #Place the hole in your drawing

---
### Select the screw type, and the hole type
![[HoleForDialog.png|FloatRight]]<span class=cmdDialog>Hardware Units</span>
Select the hardware units, either Imperial, or Metric.

<span class=cmdDialog>Screw</span>
Select a screw from the popup list.

<span class=cmdDialog>Draw</span>
Select one of the "Use" checkboxes to specify the diameter of circle to draw.
You can select from the following:
- Screw - The actual screw diameter.
- Tap - Drill size for the tap.
- Close-Fit
- Free-Fit

<span class=cmdDialog>Hole Type</span>
Select the type of hole.

<span class=cmdDialog>Round</span>
The curve traced out by a point that moves so that its distance from a given point is constant.  It's a circle.

<span class=cmdDialog>Slot</span>
The hole will be a horizontal obround twice as wide as the round hole.

<span class=cmdDialog>Drawing Units</span>
You should make sure this matches your drawing's units.  The generated hole will be scaled as per this value.

---
### Place the hole in your drawing
Upon clicking <span class=cmdDialogButton>OK</span>, you will be presented with the prompt:
<span class=cmdPrompt>Specify center of the hole:</span> 

You can keep clicking to place as many holes as you need.






---

# InfrastructureVerificationReport Command


# InfrastructureVerificationReport
`= this.blurb `



More documentation of the InfrastructureVerificationReport Command


---

# InsertFuncFrame Command


# InsertFuncFrame
`= this.blurb `



More documentation of the InsertFuncFrame Command


---

# Jump Command


# Jump
Toggles the state of the *Jump* variable, which controls whether cables jump or not



## Use
		Controls whether the intersection jumps will be applied to the selected cables during the LOOP command.
		The Jump command will report the current status of *Jump* to the command line:



## Procedure
		<span class=cmdPrompt>Jump is now OFF</span> or <span class=cmdPrompt>Jump is now ON</span>
		You can also see the current state of *Jump* in the first prompt line of the Loop command.


---

# JumperCables Command


# JumperCables
Create jumper cables, e.g. for amplifier inputs

## Use
![[Jumpers.png]]	Jumper cables can be drawn using SingleCable or MultiCable command but it's a little cludgy.  **JumperCables** makes jumper cables easy to draw.



## Procedure		

- #Select the cable type
- #Define the first jumper's start and end
- Set the horizontal landing
- Specify how many jumpers



### Select the cable type
![[CableTypePicker.png|FloatRight]]Select the type of cable that is required.  This controls the layer on which the cables will be drawn.


### Define the first jumper's start and end
You start drawing jumpers by creating a single jumper, and then saying how many you want total.

<span class=cmdPrompt>Jump from:</span>
>Select the top-most connector you are jumpering from.


<span class=cmdPrompt>Jump to:</span>
>Select the connector you are jumpering to (for the first jumper). The distance specified here is going to be used for each jumper created in the next step. All jumpers will be a consistent size and spacing.



<span class=cmdPrompt>Set horizontal landing</span>
>Specify the horizontal distance (left or right) from the connectors to draw the first jumper.


<span class=cmdPrompt>Specify how many jumpers:</span>
>Specify the total number of jumpers that you require.


**JumperCables** will now create some un-looped cables.


---

# JunctionBox Command


# JunctionBox
`= this.blurb `



More documentation of the JunctionBox Command


---

# LabelBalance Command


# LabelBalance
Add a second label to a cable which only has 1



## Use
		Through the complicated process of creating functional drawings, you may end up with cables labeled on one end only,
		but that require the label on the other end.  You could use the copy command, but that would suck.
		LabelBalance will re-balance the labels on cables that aren't labeled at both ends.



## Procedure
		
			- Select a cable or a label
			- Repeat step 1, or press <span class=keyboardKey>Enter</span> to end balancing
		
		
		### Select a cable
				<span class=cmdPrompt>Select the cable to balance or [End]<End>:</span> - Select a single- or multi-cable which only has 1 label,
				or a cable label on a cable which only has 1 label.
				The cable's label situation will be analyzed, and if there is only one label, the unlabelled end will also be labelled.
				
				
				If there aren't any labels on the cable, you will see the following prompt:
				<span class=cmdPrompt>That cable or label does not have a label to be balanced.</span>
				
				If there are already 2 labels on the cable, you will see the following prompt:
				<span class=cmdPrompt>That cable already has enough labels!</span>
				You will also receive this prompt when you attempt to label a cable which was copied from a labelled cable.
		
		
		### Repeat step 1
				Just keep clicking, just keep clicking, clicking clicking clicking...
				
				or press <span class=keyboardKey>Enter</span> to end balancing.
				
				Ha ha ha ha ha haa I like to CLIIIICK!!!
		


---

# LabelBlocks Command


# LabelBlocks
Generate text near blocks to label them



## Use
Because sometimes you've got a big drawing with lots of blocks, and you want the blocks to be labeled with their name.



## Procedure
<span class=cmdPrompt>Select Objects:</span>
User selects some blocks in the drawing

<span class=cmdPrompt>Specify a text height:</span>
User specifies a text height

### Specify a label direction
![[LabelBlocks.png|FloatRight]]This is the direction, relative to the block, in which the text should be created.


![[LabelBlocksResult.png|FloatRight]]The blocks will all be labelled with their name, using MText entities on the layer "AVG_INSTRUCTIONS".


---

# LabelDirect Command


# LabelDirect
`= this.blurb `



More documentation of the LabelDirect Command


---

# Labels Command


# Labels
Create labels from cable selection

---
## Use
Cables placed in a functional drawing require labels to act as unique identifiers.
The labels will also be created as Brady label strips to be applied to the installed cable on-site.
The Labels command allows you to quickly and easily label cables.

---
#Todo - Move the standards section into a new file
## Standards
The labelling of functional cables should follow the following guidelines, as a general rule of thumb. 
Specific project requirements may override these guidelines.

### Prefix
This should be a single letter designating the type of signal, not the type of cable.
This would allow at a glance of the wire number to know what system it would connect to.
An example would be a twisted pair cable could be used as video [DM], data, or control; a glance at the wire number would tell the reader that it would connect to that system.

Here are the recommended prefixes:

| Prefix | Use                                                                                                           |
| ------ | ------------------------------------------------------------------------------------------------------------- |
| A      | Audio, Generic                                                                                                |
| B      | Blu-Link                                                                                                      |
| C      | Control Generic<br>- RS232<br>- Contact Closure<br>- Cresnet<br>- I/O<br>- Relay                              |
| D      | Data (ethernet)                                                                                               |
| E      |                                                                                                               |
| F      | Fibre<br>- Note: Fibre can also be specified as V, D, or C, but if it is just a dry fibre line, F can be used |
| G      |                                                                                                               |
| H      |                                                                                                               |
| I      | AVOID - Looks like a 1                                                                                        |
| J      |                                                                                                               |
| K      |                                                                                                               |
| L      | Line Level Audio                                                                                              |
| M      | Microphone Level Audio                                                                                        |
| N      | Sync<br>- Video<br>- Audio                                                                                    |
| O      | AVOID - Looks like 0 (zero)                                                                                   |
| P      | Power                                                                                                         |
| Q      |                                                                                                               |
| R      | RF<br>- Wireless mic antenna<br>- Hearing assis antenna                                                       |
| S      | Speaker                                                                                                       |
| T      | Telephone                                                                                                     |
| U      | USB                                                                                                           |
| V      | Video Generic                                                                                                 |
| W      |                                                                                                               |
| X      | Intercom                                                                                                      |
| Y      |                                                                                                               |
| Z      |                                                                                                               |




### Number
This number should be a four-digit number for mid to large systems.
A small system could get away with a three-digit number if required.

The first digit could be used to dictate a separate room or system, for example:
>1000 series for Room A

>2000 series for Room B

The second number could be used to dictate a level inside the system, for example:
>1100 series for input into the DSP

>1200 series for outputs of the DSP

This will help finding number series in a drawing.

The third number could increase from 1 to 99 to follow the number of inputs and outputs.
A good standard of practice would be to reserve a number if an input is skipped or not used, for example:
>Using an eight-input device and only inputs 1 - 4 and 7, 8 are used at the point of creating the wire numbers.
>The wire numbers should be labeled A1101, A1102, A1103, A1104, A1107, and A1108 respectively (using the 1100 series numbers).
>This would allow for a wire to be added to input 5 and not having to change the numbering scheme.
>This may not work in all instances of changes to system, but should cover the minor adds and deletes.


### Suffix
Although not always required for wire numbers, the suffix can be used for some specific reasons, for example:

- In a stereo system, suffixes could be L (left) and R (right). This would ease connecting stereo devices in the system and keeping straight which is the left and right inputs/outputs.
	- A1101L - Left signal
	- A1101R - Right signal
- In an intercom system with multiple channels, the suffix can be used for channels A, B, C, D, etc.
	- X1101A - Channel A
	- X1101B - Channel B
	- X1101C - Channel C
	- X1101D - Channel D
- Some proprietary systems may require a suffix.  Crestron DM-CAT has 3 elements that can benefit from a suffix.
	- V1101D - D portion of cable
	- V1101M - M portion of cable
	- V1101N - Net portion of cable


---
## Procedure

- #Specify labelling settings in the dialog
- #Select a cable to which you'd like to apply the current label.
- Repeat step 2 until all necessary cables have been labelled.


### Specify labelling settings in the dialog
![[LabelsDialog.png|FloatRight]]The Labels dialog will be displayed, which allows you to specify all labelling settings.

<span class=cmdDialog>Empty labels</span>
Check this if you would like to create labels with no text in them.  The "label information" section will be disabled.


<span class=cmdDialogButton>Previous Label</span>
Click this button to select a previously placed label.  
The selected label's prefix and number will be used in the labels dialog.



<span class=cmdDialog>Cable Prefix:</span>
Specify the prefix to be used with the label.  Generally this is a single letter.  We do not use hyphens in our cable labels.


<span class=cmdDialog>Desired Cable Number:</span>
Specify the desired starting cable number.  The tool will automatically figure out what the next available number is, given the current prefix and starting number.
This number will automatically increment while labelling cables.


<span class=cmdDialog>Use a set length</span>
Check this if you would like the tool to automatically pad the label out to a specific length
Supply the target length in the accompanying edit box.


<span class=cmdDialog>Override Mode</span>
Defines the current override mode.  Select from the following options:
- <span class=cmdDialog>Safe</span>
	- Never creates a duplicate label, will simply skip numbers if there is already a label with the current number.
- <span class=cmdDialog>Confirm</span>
	- If the tool is about to create a duplicate label, will ask the user to confirm first.
- <span class=cmdDialog>Override</span>
	- Doesn't give a shit, just creates labels regardless of duplication potential.

<span class=cmdDialog>Next available label:</span>
Provides a preview of the next available label.

<span class=cmdDialog>Label Creation</span>
Defines the current creation mode.  Select from the following options:

<span class=cmdDialog>Both (where allowed)</span>
Creates labels on both ends of the selected cable, or only the output if the cable is too short.

<span class=cmdDialog>Inputs only</span>
Creates only labels on inputs.  If the cable connects 2 inputs, both ends of the cable will be labelled.  If the cable connects 2 outputs, neither end will be labelled.

<span class=cmdDialog>Outputs only</span>
Creates only labels on outputs.  If the cable connects 2 outputs, both ends of the cable will be labelled.  If the cable connects 2 inputs, neither end will be labelled.

---
### Select a cable to which you'd like to apply the current label.
![[Labels.png|FloatRight]]Upon accepting the settings in the Labels dialog by clicking <span class=cmdDialogButton>OK</span>, you can start labelling cables.

<span class=cmdPrompt>Select the cable to label - (L103): or [Skip/End]&lt;End>:</span>
Select a Cable to label.
If you select a cable which doesn't currently have labels associated with it, the cable will be labelled with label blocks at either end of the cable.
The tool will automatically increment the label number, according to the Override Mode setting from the dialog.
The labels will be placed on the layer "AVG_Wire_ID_Text".

<span class=cmdPrompt>Skip</span>
Skip the number being shown in the prompt.  This will increment the label number, according to the Override Mode setting from the dialog.

<span class=cmdPrompt>End</span>
End the Labels command.  Pressing <span class=keyboardKey>Enter</span> has the same effect.	

---
## Things you should NEVER do with the labels

- Never delete one label without deleting it's sibling, if there is one.
- Never copy labels onto other cables.  Those cables won't recognize their labelled-ness unless they are directly labelled.
- Never move a label independent of the cable it was labelling.  Move them together if you ever do.

---
### Things you probably want to do with the labels

- Change the contents of labels one at a time.
- List the labels that are found in the current drawing.
- Balance cables that only have one label.
- Find unlabelled cables.
- Dump labels to an excel spreadsheet, for brady label printing.


---

# LanPatchLabels Command


# LanPatchLabels





---

# LaserDown Command


# LaserDown
`= this.blurb `



More documentation of the LaserDown Command


---

# LaserTestUp Command


# LaserTestUp
`= this.blurb `



More documentation of the LaserTestUp Command


---

# LaserTools Command


# LaserTools
`= this.blurb `



More documentation of the LaserTools Command


---

# LaserUp Command


# LaserUp
`= this.blurb `



More documentation of the LaserUp Command


---

# LaySel Command


# LaySel
Get a key name for a specific layer



Displays a list of all Aligned Vision Group layers and their key name, allowing the user to select a layer, and have it's key name stored in the windows clipboard, to be pasted into code somewhere.
![[LayerSelect.png|FloatLeft]]
All layers that may be used by the Aligned Vision Group AutoCAD system must be "known about" by the code.
Each layer has it's name, colour, linetype, plot-style, and other settings, along with a key name, stored in a specific AutoCAD dwg file.


---

# LCDManage Command


# LCDManage
LCDManager

---
## Select LCD and Mount
![[LCDMan-Selector.png]]
	<dl>
		<dt><span class=cmdDialog>Displays</span></dt>
		<dd>Select the desired display in this listbox.
		The selection is managed with the LCD management dialog.
		</dd>
		<dd>
			Upon selecting a display, the "Mounts" selection will update to only show the mounts which are compatible with the display, using the following criteria:
			
				- The display and mount must have at least 1 (one) VESA pattern in common.
				- The display must weigh less than the mount's weight capacity.
			
		</dd>

		<dt><span class=cmdDialog>Mounts</span></dt>
		<dd>Select the desired mount to go with the desired display.
		The selection is managed with the Mount management dialog.
		</dd>

		 <dt><span class=cmdDialog>Search</span></dt>
		 <dd>Specify a search string. There is a separate search field for displays and for mounts, and they operate independently</dd>

			<dt><span class=cmdDialogButton>Part Manager</span></dt>
			<dd>Launch the PartManager dialog, allowing you to edit or create new parts</dd>

		<dt><span class=cmdDialogButton>OK</span></dt>
		<dd>Accept the current selection, and proceed to detail creation.</dd>

		<dt><span class=cmdDialogButton>Cancel</span></dt>
		<dd>Exit the command, don't create a detail.</dd>
	</dl>

---
## Specify elevation settings
![[LCDManage-SettingsDialog.png]]

	Settings for what to include and where are input in the "LCD Elevation Settings" dialog:
	
	<dl>
		<dt><span class=cmdDialog>LCD Mounting Height</span></dt>
		<dd>Specify the mounting height for the display in the edit box.  
		Select what part of the display this dimension is to.</dd>
		
		<dt><span class=cmdDialog>Camera</span></dt>
		<dd>Select a camera from a list of options, or "None".
		Specify the mounting location relative to the display.</dd>
		
		<dt><span class=cmdDialog>Boxes</span></dt>
		<dd>Allows you to add boxes to the elevation drawing.
			<dl>
				<dt><span class=cmdDialog>Box Height</span></dt>
				<dd>Specify the box height in the edit box, or select "LCD Center" to place the boxes centered on the display.</dd>
				
				<dt><span class=cmdDialog>Type</span> & <span class=cmdDialog>Size</span></dt>
				<dd>Select the type and size of box to add to the elevation.</dd>
				
				<dt><span class=cmdDialogButton>Add</span></dt>
				<dd>Add a box, as currently specified in the drop-downs, to the elevation drawing.</dd>
				
				<dt><span class=cmdDialogButton>Delete</span></dt>
				<dd>Delete the currently selected box item from the list</dd>
			</dl>
		</dd>
		
		
		<dt><span class=cmdDialog>Blocking</span></dt>
		<dd>Allows you to add 5/8" plywood blocking to the elevation drawing.
			<dl>
				<dt><span class=cmdDialog>Use</span></dt>
				<dd>Toggles the use of the blocking</dd>
				
				<dt><span class=cmdDialog>% of Screen Size</span></dt>
				<dd>Defines the size of the blocking, as a percentage of the screen size.</dd>
			</dl>
		</dd>
	</dl>




---
## LCD detail creation
![[LCDManage-Results.png]]
Upon accepting a display and a mount, you will be asked to place it in modelspace:
	<dl>
		<dt><span class=cmdPrompt>Pick the center of the display:</span></dt>
		<dd>Specify the desired center of the display.</dd>
	</dl>



The LCDManage command will search for blocks,
and if it finds them, it will use them.
Otherwise, the tool will create the geometry based upon the display and mount settings.
	<dl>
		<dt>Display blocks</dt>
		<dd>Stored in "...\\Engineering Cad Standards\\Blocks\\LCD Elevations\\Displays\\"</dd>
		<dd>
			<dl>
				<dt>Front View</dt>
				<dd>Named "AVG_DISP_D_MANU~MODEL_FRONT"</dd>
				<dd>Origin is at the VESA center of the display.</dd>

				<dt>Side View</dt>
				<dd>Named "AVG_DISP_D_MANU~MODEL_SIDE"</dd>
				<dd>Origin is at the VESA center height, along the back/right edge of the side view.</dd>
			</dl>
		</dd>

		<dt>Mount blocks</dt>
		<dd>Stored in "...\\Engineering Cad Standards\\Blocks\\LCD Elevations\\Mounts\\"</dd>
		<dd>
			<dl>
				<dt>Front View</dt>
				<dd>Named "AVG_DISP_M_MANU~MODEL_FRONT"</dd>
				<dd>Origin is at the VESA center of the mount.</dd>

				<dt>Side View</dt>
				<dd>Named  "AVG_DISP_D_MANU~MODEL_SIDE"</dd>
				<dd>Origin is at the VESA center height, along the front/left edge of the mount.</dd>
			</dl>
		</dd>
	</dl>




---

# LimBox Command


# LimBox
User selects objects, a box is drawn using the limits of the objects



## Use
		Designed specifically for laser-cutting scenarios where it is vital to know the absolute limits of a given selection of elements.
		The generated rectangle is run on the laser in test mode to ensure that the elements will fit on the material being used.
		
		You can also use this command to find the geometric center of a given selection of elements, which can be used to center things on layouts, or whatever.



## Procedure
		![[LimBox.png|FloatRight]]
		<span class=cmdPrompt>Select objects to create a LimBox around:</span><span class=cmdPrompt>Select objects:</span>
				Select the objects you want to know the limits of.
		
		
		The selected objects will be analyzed to figure out their collective limits in space, then a polyline will be drawn on the laser testing layer.


---

# LinkBubbles Command


# LinkBubbles
Show or traverse the link between bubbles



Bubbles are placed as pairs, either with Bubbler, SingleCable, or MultiCable.
Sometimes, when the drawing has become more complicated, you may lose track of where bubble pairs are relative to each other.
LinkBubbles provides a simple means of seeing where a bubble's sibling is.


## Procedure

	<dl>
		![[LinkBubbles-Temporary.png|FloatRight]]
		<dt><span class=cmdPrompt>Hover over a bubble to show the link, or <End>:</span></dt>
		<dd>Hovering your mouse over a bubble which has a sibling will cause a temporary dashed link line to appear,
		linking the selected bubble with it's sibling.</dd>


		
		
		![[LinkBubbles-Permanent.png|FloatRight]]
		Once you are hovering over a bubble, the prompt will change:
		<dt><span class=cmdPrompt>Left-click to show link, Right-click to traverse, or <End>:</span></dt>
		<dd>Left-clicking will change the link line to a solid line and make it permanent.</dd>
		<dd>Right-clicking will cause you to "traverse" the bubble link,
		panning the drawing over to the sibling bubble.</dd>

		
		Pressing <span class=keyboardKey>Enter</span> at any time will end the command.
	</dl>


---

# LispDir Command


# LispDir
Open the Lisp directory in windows explorer



Opens a windows explorer window pointing to the Aligned Vision Group Engineering CAD Standards "LISP Tools" directory


---

# ListAllGear Command


# ListAllGear





---

# ListDwgs Command


# ListDwgs
List all drawings as selected by the user



Managing a drawing list can be a pain.  ListDwgs aims to fix this,
by allowing you to create a drawing list, or update an existing one,
based upon the contents of the layouts in the selected drawings.
## Procedure

	
		- Select drawing files to add to the list
		- Filter out the desired layouts from the file
		- Select which sheets to list and show in the drawing list
		- Place the drawing list block
	
	OR
	
		- Have an existing drawing list block selected before running ListDwgs
		- Allow the drawing list information to update
		- Make any desired changes to the drawing list
		- Update the block by clicking <span class=cmdDialogButton>OK</span>
	


## The ListDwgs dialog
![[ListDwgs-Dialog.png|FloatRight]]

	<dl>
		<dt><span class=cmdDialogButton>Add Drawing</span></dt>
		<dd>Opens a file selection window,
		allowing you to select multiple files whose sheets will be added to the list.</dd>

		<dt><span class=cmdDialogButton>Remove Sheets</span></dt>
		<dd>Completely deletes the currently selected sheets from the list.
		This is not the suggested method,
		as these sheets will be added back into the list automatically when you run ListDwgs on this list block later.
		Instead, use the "Use" option.</dd>

		<dt><span class=cmdDialog>Hyphenate Descriptions</span></dt>
		<dd>If this is checked, when the table is generated,
		The descriptions will adopt hyphens between each line extracted from the title block.</dd>

		<dt><span class=cmdDialogButton>Use</span></dt>
		<dd>Toggles the currently selected sheets' "Use" property.
		If a sheet has "Use" checked, it will be included in the drawing list block.</dd>

		<dt><span class=cmdDialogButton>Inc.</span></dt>
		<dd>Toggles the currently selected sheets' "Inc." property.
		If a sheet has "Inc." checked, it will be checked in the drawing list block.</dd>

		<dt><span class=cmdDialogButton>Move Up</span></dt>
		<dd>Move the currently selected sheets up in the list.</dd>
		
		<dt><span class=cmdDialogButton>Move Down</span></dt>
		<dd>Move the currently selected sheets down in the list.</dd>

		<dt><span class=cmdDialogButton>Add Blank Row</span></dt>
		<dd>Add a blank row to the list below the currently selected sheet.</dd>

		<dt><span class=cmdDialogButton>Create DWG List Table</span> or <span class=cmdDialogButton>Update DWG List Table</span></dt>
		<dd>Accept the changes to the drawing list, and create a new,
		or update the previously selected drawing list block.</dd>

		<dt><span class=cmdDialogButton>Cancel</span></dt>
		<dd>Discard any changes, don't create or update any drawing list blocks.</dd>
	</dl>

		


![[ListDwgs-Results.png|FloatRight]]
You are allowed to create as many different drawing list blocks as you would like.


---

# ListDwgsOld Command


# ListDwgsOld
List all drawings as selected by the user



Please see ListDwgs.


---

# ListFiles Command


# ListFiles
Allow user to select files in a specific folder, dump them to a text file

## Use
Because having a list of files can be super helpful, if you want to check them off, or whatever.

## Procedure
A file selector will be displayed, allowing you to select multiple files.
The list of selected files will be exported to a text file.



---

# ListLabels Command


# ListLabels
List all used labels in drawing


Even though the Labels tool can automatically avoid duplicates,
It may be useful to know what ranges of labels have or haven't been used.
**ListLabels** collects a list of all used labels found in the current drawing,
exports them to a text document, and opens it.


---

# ListRiserConnections Command


# ListRiserConnections





---

# ListRiserRooms Command


# ListRiserRooms
`= this.blurb `



More documentation of the ListRiserRooms Command


---

# LoadAVToolsArxProjects Command


# LoadAVToolsArxProjects
`= this.blurb `



More documentation of the LoadAVToolsArxProjects Command


---

# LoadAVToolsDLL Command


# LoadAVToolsDLL
`= this.blurb `



More documentation of the LoadAVToolsDLL Command


---

# LoadTestARXProjects Command


# LoadTestARXProjects
`= this.blurb `



More documentation of the LoadTestARXProjects Command


---

# LocationBox Command


# LocationBox
`= this.blurb `

Generates a Location Box

![[Location Box#Location Box]]

Location boxes allow for more specificity in defining the location for a given component.

## Procedure
![[LocationBoxes.png|FloatRight]]<span></span>
- #Draw the location box
- #Provide a label

## Draw the location box
You can create a location box in 3 different ways:
- Manually specify opposite corners of a rectangle.  Works exactly like the `Rectangle` command.
- Manually specify points on an arbitrary polyline.  Works similar to the `Polyline` command.
- Select components in the drawing, and a rectangle will be automatically created which envelops the selected components, and adds a margin, based upon the settings in LocationBoxOptions

You will generally get better results by doing it manually.

## Provide a label
A Polyline entity will be created for the location box.
An MText entity will also be created, and the text editor interface will be activated, allowing you to type a label, change the width, the linebreaks, etc.
The MText entity is created with a background mask, so that it occludes the location box polyline.



#todo reference the Completefunctionalscan article in here to wrap up it's contribution to scans
## Things that you probably want to do to location boxes

- Eventually, you'll need to add some components to the inside of a location box, and it won't be big enough, or you'll remove some, and need to make it smaller. You can use the `stretch` command to make the box bigger or smaller.  After changing the box size, run LocFix to re-align the text to the center of the bottom.
- You'll probably be putting a device in the box.  It should go in the top-right corner of the box, not touching the edges.
- The following commands use the relationship between functional components, location boxes, cable labels, and devices to compile schedules.

- GearLister
- CablePullSchedule
- CableLister

>[!NOTE]
> Location boxes can be nested.  The locations will be concatenated during any of the above data extraction tools, to provide the specific locations.

## Things you shouldn't do to location boxes
- Never move the text or the polyline individually.  The text should always be in the middle of the bottom line of the box. If it's not, tools that extract information from location boxes won't know what text to look at.
- Never delete one of the text or the polyline.  If you are deleting a location box, delete both.


---

# LocationBoxOptions Command


# LocationBoxOptions
`= this.blurb `



More documentation of the LocationBoxOptions Command


---

# LocationFix Command


# LocationFix
`= this.blurb `



More documentation of the LocationFix Command


---

# LocFix Command


# LocFix
Correct sloppy placement/editing of a location box and it's text

Most location box stretches occur horizontally.
After expanding and contracting the sides of a location box, the text will inevitably become off-center.
Fixing this is as simple as selecting the text and grip-editing to move it to the midpoint of the bottom line of the location box polyline.
I felt that was too much work, because I'm lazy.

## Procedure


<span class=cmdPrompt>Select a location box line to fix:</span>
>Select the polyline of the location box. The text will be automatically re-aligned to the midpoint of the bottom line of the polyline, and the text editing interface will appear, allowing you to make any additional changes to the label.


---

# LockAll Command


# LockAll
Lock all layers



## Use
		It may be useful to lock all layers in a drawing.



## Procedure
		Immediately locks all layers in the drawing.
		Opposite of the command UnLockAll


---

# LOOP Command


# LOOP
Add loops to cables where they intersect

---
## Use
![[CablesUnlooped.png|FloatRight]]Cables are drawn as polylines without any fillets on the corners, as they are easier to work with, stretch, etc, if they are composed of only straight lines.

![[CablesLooped.png|FloatRight]]However, when it comes time to print the functional drawing, it looks nicer if the cables have filleted corners, and also that the cables appear to jump over each other where they cross.

This can be accomplished by running the command LOOP














---
## Procedure
<span class=cmdPrompt>Select the lines to loop (Jump is ON):</span>
<span class=cmdPrompt>Select objects:</span> Select the cables that you want to have looped.
Because of the fact that the Loop command will need to analyze all selected lines, and figure out if they intersect, where, and at what angle, 
the number of cables selected will increase the amount of work necessary in a exponential rate.  For this reason, it's best to run the Loop command with a limited number of cables.
Limiting yourself to a single funcFrame at a time is a good rule of thumb.


The related command Jump will toggle the *Jump* setting.
This controls whether the intersection jumps will be applied to the selected cables.
You can see the current state of *Jump* in the first prompt line of the Loop command.


Loop is the opposite of the command DeLoop


---

# Lunch Command


# Lunch
Tell the user what's for lunch



Choosing what to eat for lunch is one of the greatest crises in the modern working day.
The Lunch command pushes this responsibility off to the computer.
Computers never make mistakes.

{{note(text:The choices available are based around the Aligned Vision Group office.
Sorry remote workers, you may need to decide on your own.)}}


---

# MakeAllBlocksExplodable Command


# MakeAllBlocksExplodable
`= this.blurb `



More documentation of the MakeAllBlocksExplodable Command


---

# MakeAssocObject Command


# MakeAssocObject
`= this.blurb `



More documentation of the MakeAssocObject Command


---

# MakeCardFrame Command


# MakeCardFrame
Create a cardframe-style functional block



Allows for the creation of various cardframe-based functional gear blocks.
## Procedure
MakeCardFrame follows the same procedure, regardless of which frame type you select:

- Select a frame style.
- Select a specific frame product.
- Configure the frame with cards.
- Place the cardframe into the drawing.


## Select a frame style
![[MakeCardFrameDialog1.png|FloatRight]]
Select a frame style from the list:

	- Extron AAP
	- Corning Fiber Patch
	- Biamp Tesira
	- Biamp Audiaflex
	- Crestron DM Matrix
	- Extron XTP
	- AMX DGX
	- AMX HydraPort
	- QSC Q-Sys
	- BSS Soundweb




## Select a specific frame product
![[MakeCardFrame-FrameSelect-Tesira.png|FloatRight]]
Select and configure the selected frame.  Some systems provide more options than others, but the concept is identical across all types.
Some of the frame selector dialogs will include 2 sections, "Config Needed", and "PutGear".
Any of the devices listed in the "PutGear" section are in fact basic functional blocks, and clicking on the button will launch PutGear with that device selected.

![[MakeCardFrame-FrameSelect-AAP.png|FloatLeft]]
The Extron AAP selector functions just a litte differently.
Instead of simply selecting the frame by clicking a button, you must specify the type, model, and style.
There were simply too many options to do it the same as the others.
The Extron AAP selector contains AAP frames made by other manufacturers, not only Extron.


## Configure the frame with cards.
Now you must specify what cards go where in the frame.  There are 2 different ways of doing this:

- ![[MakeCardFrame-CardSelect-Tesira.png|FloatRight]]
	Select the card type, and add it to the frame.  Works for the following frames:
	
	- Extron AAP
	- Corning Fiber Patch
	- Biamp Tesira
	- Biamp AudiaFlex
	- AMX HydraPort
	
	There are certain rules about what cards are allowed to go in what order, and this dialog takes care of all that thinking.
	The Extron AAP card selector has slightly more options, as the cards are categorized by type and style.
	
	
- ![[MakeCardFrame-CardSelect-DM.png|FloatRight]]
	Select the card type for each specific slot.  Works for the following frames:
	
	- Crestron DM Matrix
	- Extron XTP
	- AMX DGX
	- QSC Q-Sys
	- BSS Soundweb
	
	Except for Input/Output differences, any card is allowed to go in any slot in these frames.
	<dl>
		<dt><span class=cmdDialog>Cascade</span></dt>
		<dd>If this is checked, setting a card will cause the same card to be set in the next slot,
		all the way down the column.
		If you previously set one of the cards later in the column, the cascade will only flow until it hits that slot.
		Cascade is the easiest way of changing a large number of cards at once.
		</dd>
	</dl>
	
	


## Place the cardframe block into the drawing
![[MakeCardFramePlace.png|FloatRight]]
Upon accepting the selection of cards, specify the location in the drawing where the cardframe should go.
The cardframe block will be named "MANU ~ MODEL Frame #", where MANU is the manufacturer, MODEL is the cardframe name, and # is an auto-incremented number.
Each consecutive cardframe created of a given type will get the next number.

The block will be placed on the layer "AVG_Equipment".
In addition to the cards specified in the Configurator dialog, each cardframe gets created with a number of fixed connectors.
These connectors represent the connectors that are built into the frame.
With DM, XTP, DGX, Q-SYS, and Soundweb, the block can be created with split left and right audio connectors.
By default, stereo connections are created as a single visible connector.
All functional blocks are created with two attributes, "IP" and "ID", which are positioned beneath the block.  These can be used for any purpose.

{{note(text:Cardframe blocks are not pushed to the library, and aren't available through PutGear.)}}

## Things you probably want to do with the cardframes


- Edit the cardframe to change the cards.
- Clone the cardframe to make a new one identical to the first.
- Split the cardframe visually into 2 or more blocks so that it can fit on the page.



---

# MakeConduits Command


# MakeConduits
Create a bunch of conduits



MakeConduits draws a number of conduits together in an offset bus, to a common location.
This tool currently only "knows" about one way of connecting from a device,
and that's in the middle of the top or bottom of the device block.
Multiple conduit connections will have to be created manually by the user.

For the purpose of this tool, it is assumed that conduits travel a specific type of path.

	- A vertical segment
	- A horizontal segment
	- A vertical segment



## Procedure

	
		- Select one or more devices
		- Draw the conduits up or down by a set amount
		- Land all of the drawn conduits to a common location
	


## Select one or more devices
Simply select any devices that you would like to draw conduits from.

## Draw the conduits up or down by a set amount

	<dl>
		<dt><span class=cmdPrompt>Set the minimum height or [Buss(Off)]: </span></dt>
		<dd>Here, you are setting the vertical distance from the selected devices,
		to the first conduit to turn.</dd>
		<dd>If you are drawing upward from the devices,
		this will be the vertical distance from the highest device to the lowest conduit.</dd>
		<dd>If you are drawing downward from the devices,
		this will be the vertical distance from the lowest device to the highest conduit.</dd>
		<dd>Choosing the <span class=cmdPrompt>Buss</span> option will toggle bussing.  
		When "On", the conduits will leave their respective devices and join a single bus.
		When "Off", each conduit will be offset from the previous one.</dd>
	</dl>


## Land all of the drawn conduits to a common location

	<dl>
		<dt><span class=cmdPrompt>Set the horizontal distance or [Buss(Off)]: </span></dt>
		<dd>Here, you are setting the horizontal distance from the selected devices,
		to the first conduit to turn vertically.
		You are also setting the vertical position of the end of the conduits</dd>
		<dd>If you are drawing to the right of the devices,
		this will be the horizontal distance from the right-most device to the left-most conduit.</dd>
		<dd>If you are drawing to the left of the devices,
		this will be the horizontal distance from the left-most device to the right-most conduit.</dd>
		<dd>Choosing the <span class=cmdPrompt>Buss</span> option will toggle bussing.  
		When "On", the conduits will leave their respective devices and join a single bus.
		When "Off", each conduit will be offset from the previous one.</dd>
	</dl>



At this point, the conduits have been drawn.
They are simple polyline objects, which can be moved, copied, deleted, etc.

## Things you probably want to do with the conduits:

	
		- Add fillets to the conduits
		- Remove fillets from the conduits
		- Label conduit contents, as specified in DeviceManager
		- Label conduit contents, specified manually
	


---

# MakeDCutouts Command


# MakeDCutouts
Create an array of D-Cutout blanks/fillers



![[DCutouts.png|FloatRight]]
There are a number of different blanks or mounting blanks that occasionally need to be cut from P95 acrylic on the laser.
MakeDCutouts simplifies this process.


## The MakeDCutouts dialog
![[MakeDCutoutsDialog.png|FloatRight]]

	<dl>
		<dt><span class=cmdDialog>Style</span><dt>
		<dd>
			<dl>
				<dt><span class=cmdDialog>Style:</span></dt>
				<dd>Select the desired style from the drop-down list.</dd>

				<dt><span class=cmdDialog>Hole Radius:</span></dt>
				<dd>If using the "Hole" style, specify a hole radius.</dd>
			</dl>
		</dd>

		<dt><span class=cmdDialog>Array</span></dt>
		<dd>The cutouts will be created in an array
			<dl>
				<dt><span class=cmdDialog>Fill Array</span></dt>
				<dd>If checked, you will specify a rectangle, which will be filled with blanks.</dd>

				<dt><span class=cmdDialog>Rows:</span></dt>
				<dd>Specify the number of rows required.</dd>

				<dt><span class=cmdDialog>Columns:</span></dt>
				<dd>Specify the number of columns required.</dd>
			</dl>
		</dd>

		<dt><span class=cmdDialogButton>OK</span></dt>
		<dd>Accept the current settings, and proceed to create the cutouts.</dd>

		<dt><span class=cmdDialogButton>Cancel</span></dt>
		<dd>Exit the command, don't create any cutouts.</dd>
	</dl>


When created, the cutouts will be on the proper layer for the laser to cut them out of P95 acrylic.
The cutouts will be spaced out properly for the laser width.

{{devNote(text:Crashes when style = "Hole" and no radius provided.)}}


---

# MakeFreeAir Command


# MakeFreeAir
`= this.blurb `



More documentation of the MakeFreeAir Command


---

# MakeFrench Command


# MakeFrench
Make a drawing french



Perform a flawless translation of a drawing from english to french.


---

# MakeGear Command


# MakeGear
Create functional gear block



MakeGear creates blocks for use in functional drawings which represent audio/video/control components.
## Naming Dialog
![[MakePartInFunctional.png]]

- Type - Select what type of block you are creating.  Select from the following:	
	- Functional - Anything connected.  You will define full connector complement for the block.
	- Accessory - Additional items to the system.  You will only define a header.  Accessories do not plot, but are captured by GearLister.	
	A given part must be either "Functional" or "Accessory".  Attempting to define a part as both will result in only the newest one being available.  The other will be deleted.


- Manufacturer - Select an existing manufacturer from the drop-down list, or provide a manufacturer name in the text field.
If you supply a manufacturer name, and it matches an existing one, that manufacturer will be selected in the drop-down list, and the text field will be greyed out.
If the manufacturer field is selected, and you need to provide a new one, select "New Manufacturer" from the drop-down list.

- Model - Provide a model name in the text field.

- Description - Provide a description in the text field.


The provided Manufacturer and Model values will be combined in order to generate file names:
- The Part Information file 
- The functional block file (if not accessory)
Any illegal characters supplied in Manufacturer and Model will be replaced while generating file names.  The provided values will be used directly in the text entities in the blocks


- Use Attributes - Instead of having static text in the header of the block, you can create the block with attributes.
The attributes allow each instance of a block to have different header information.
This is especially useful for Generic blocks, such as a cable box, when we don't know the exact model.


- Custom Header Manufacturer & Model - Only active when Custom Header is checked.  The values provided here will only affect the text inside of the block.


- Header Preview - You will see a preview of the functional block header at the bottom of the dialog.  This is how the text will appear in the completed block.


- <span class=cmdDialogButton>OK</span> - Accept the values and proceed to the block creation stage.
- <span class=cmdDialogButton>Cancel</span> - Completely end the MakeGear command.
- <span class=cmdDialogButton>Make CardFrame</span> - Launches the command MakeCardFrame.



---
## Naming Conflicts
![[MakeGearFileConflict.png]]
The Manufacturer and Model will be combined to create the block name - "MANUFACTURER ~ MODEL". Illegal characters will be replaced in order to generate the file and block names.
This block will be stored in the folder "...\\Engineering Cad Standards\\Blocks\\Functionals\\MANUFACTURER\\".
If there is already a block by that name, or if there is an accessory stored by that name,
the block conflict dialog will be displayed.



- <span class=cmdDialogButton>Choose new info</span> will send you back to the block naming dialog to supply new info.
- <span class=cmdDialogButton>Redefine</span> will allow you to create the block, and will push the block to the library, overwriting the existing block definition.  This will NOT overwrite existing blocks in other drawings, that's not how blocks work.
- <span class=cmdDialogButton>Cancel</span> will completely end the MakeGear command.





![[MakeGearFileConflict2.png]]
If you are attempting to define an accessory where it already exists as a functional block, you will also be presented with this additional dialog.
	
- <span class=cmdDialogButton>Redefine</span> will allow you to create teh block, and will overwrite the existing block definition.
- <span class=cmdDialogButton>Cancel</span> return to the block naming dialog to supply new info.
	



Upon completing the process of naming the functional block, you will now be tasked with selecting a location for the block, and then defining the connectors.

---
## Block Creation
<span class=cmdPrompt>Specify a starting point for the gear:</span> You are selecting the location for the middle of the left end of the first input connector.


If you are creating a "Functional" block, the next step is defining all connectors, first on the input side, then on the output side.
"Accessories" have no connectors, and will be complete at this point in time.


<span class=cmdPrompt>-------------------------------------</span>
<span class=cmdPrompt>------Building input connectors------</span>
<span class=cmdPrompt>-------------------------------------</span>
<span class=cmdPrompt>Specify connector label or [Blank/Card/MUlti/End/Undo]:</span> Specify a connector label.
This is the text that will go inside of the block, next to the connector.		
{{note(text:If you need to label a connector with "B" "C" "MU" "E" or "U", provide the label between double quotes.  Otherwise, you will trigger the option.)}}
<span class=cmdPrompt>Specify connector type:</span> Specify the connector type.  This is the text that will go within the connector.
Use the prompts to define all input connectors, then <span class=cmdPrompt>End</span> to end the input side.
<span class=cmdPrompt>-------------------------------------</span>
<span class=cmdPrompt>------Building output connectors-----</span>
<span class=cmdPrompt>-------------------------------------</span>
Define all output connectors, and when done, <span class=cmdPrompt>End</span> to end block creation.  Successful block creation will be accompanied by the following at the prompt:
<span class=cmdPrompt>ATTSYNC complete.</span>
<span class=cmdPrompt>Created a block of size 38.82Kb.</span> Which tells us the size of the block, which is of no value whatsoever to anybody.
The block now exists in the library, and can be placed using PutGear.
All functional blocks are created with two attributes, "IP" and "ID", which are positioned beneath the block.  These can be used for any purpose.


---
## Options
<span class=cmdPrompt>Blank</span> Leaves the current connector space empty.  No connector is created, but the process is moved forward as if a connector has been placed.
<span class=cmdPrompt>Card</span> Change to card mode.  More connectors will be placed, and when Card mode is ended, the card will be created.
<span class=cmdPrompt>MUlti</span> Specify that you want to create multiple connectors with the same base.
<span class=cmdPrompt>End</span> If on the input side, ends the input connectors and moves to the output side.  If on the output side, ends block creation.  Pressing <span class=keyboardKey>Enter</span> will End.
<span class=cmdPrompt>Undo</span> Undoes the creation of the previous connector.


---
## Multiples
![[MakeGearMults.png]]
<span class=cmdPrompt>Specify label base:</span> Specify the part of the connector labels that you want to be common among the multiple connectors.
<span class=cmdPrompt>From #:</span> Specify the starting number (or letter).
<span class=cmdPrompt>To #:</span> Specify the ending number (or letter).
<span class=cmdPrompt>Numbers as [Prefix/Suffix/None] &lt;Suffix>:</span> Specify if the numbers (or letters) should be placed before or after the label base, or not used at all.
<span class=cmdPrompt>Specify Connector type:</span> Specify the connector type.  This is the text that will go within the connector. You aren't limited to numbers for incrementing.  You can specify letters, but only one, so you can make "COM-A" - "COM-G".


---
## Card
![[MakeGearCard.png]]
Once <span class=cmdPrompt>Card</span> has been activated, the prompt will change to reflect this: <span class=cmdPrompt>Specify connector label or [Blank/Card(ON)/MUlti/End/Undo]:</span>
Create all the connectors that need to go in the card.
<span class=cmdPrompt>Card(ON)</span> - End the card.
<span class=cmdPrompt>Name the card:</span> Provide a name for the card.


---
## Things you can do to functional gear

- Put the gear into a functional drawing.
- Flip the gear horizontally, to swap inputs and outputs.
- Create a clone of the gear.
- Push the gear back to the library, after making changes to the block.
- Compile a list of selected gear.




---

# MakeGearClump Command


# MakeGearClump
`= this.blurb `



More documentation of the MakeGearClump Command


---

# MakeLayoutFromLayoutFrame Command


# MakeLayoutFromLayoutFrame
Create a layout from an existing layout frame



An amazing, wonderous command, which would do the following for a selected layout frame:

	- Create a layout
	- Copy the information from the functional frame to the titleblock on the layout.
	Equivalent to PushFrameInfoToLayout,
	or GetInfoForLayout.
	- Create a new viewport, or select the main viewport,
	and focus it upon the selected functional frame.

but the viewport part was incredibly broken, and caused drawings to become corrupted,
so the entire command had to be completely thrown out the window.
There is some hope that this will eventually work again.


---

# MakeNotFreeAir Command


# MakeNotFreeAir
`= this.blurb `



More documentation of the MakeNotFreeAir Command


---

# MakeODCLOutline Command


# MakeODCLOutline
`= this.blurb `



More documentation of the MakeODCLOutline Command


---

# MakePanel Command


# MakePanel
Create a functional panel block



MakePanel creates blocks for use in functional drawings which represent audio/video/control components.
## Naming Dialog
![[MakePanel.png|FloatRight]]

- <span class=cmdDialogButton>Block Name</span> - Click this button to get the next available auto panel name.
The panel name will be in the format "AVG_CUSTOM PANEL #", where # is the next available number.
Alternatively, you can supply a custom block name in the text field.
- Manufacturer - Provide a manufacturer name in the text field
- Model - Provide a model name in the text field.

- Use Attributes - Instead of having static text in the header of the block, you can create the block with attributes.
The attributes allow each instance of a block to have different header information.
This is especially useful for Generic blocks, such as a cable box, when we don't know the exact model.

- Narrow Panels - If you are insane, you might get the feeling that the panels could be narrower, and allow for more components on a drawing.
This check box will create the panel at half the normal width, but you aren't crazy, so you'll never use this.

- Header Preview - You will see a preview of the panel block header at the bottom of the dialog.  This is how the text will appear in the completed block.

- <span class=cmdDialogButton>OK</span> - Accept the values and proceed to the block creation stage.
- <span class=cmdDialogButton>Cancel</span> - Completely end the MakePanel command.




## Naming Conflicts
![[MakePanelFileConflict.png|FloatRight]]
The supplied block name must be unique in the current drawing.
If you provide the name of a block which already exists in the current drawing, you will be alerted to this fact.
You must provide a unique name.


Upon completing the process of naming the panel block, you will now be tasked with selecting a location for the block, and then defining the connectors.

## Block Creation
<span class=cmdPrompt>Specify a starting point for the gear:</span> You are selecting the location for the middle of the left end of the first input connector.
<span class=cmdPrompt>Specify direction [Input/Output]<Input></span> Next, specify whether this is an input or output panel.
Unlike MakeGear blocks, panels only have connectors on one side.
<span class=cmdPrompt>-------------------------------------</span>
<span class=cmdPrompt>------Building input connectors------</span>
<span class=cmdPrompt>-------------------------------------</span>
<span class=cmdPrompt>Specify connector label or [Blank/Attribute/MUlti/Group/End/Undo]:</span> Specify a connector label.
This is the text that will go inside of the block, next to the connector.		
{{note(text:If you need to label a connector with "B" "A" "MU" "G" "E" or "U", provide the label between double quotes.  Otherwise, you will trigger the option.)}}
<span class=cmdPrompt>Specify connector type:</span> Specify the connector type.  This is the text that will go within the connector.
Use the prompts to define all connectors, then <span class=cmdPrompt>End</span> to end block creation.

{{note(text:Panel blocks only exist in the current drawing.  They are not and shouldn't be pushed.  Panel blocks can be copied between drawings, but there is potential for naming conflicts)}}

## Options
<span class=cmdPrompt>Blank</span> Leaves the current connector space empty.  No connector is created, but the process is moved forward as if a connector has been placed.
<span class=cmdPrompt>Attribute</span> Creates the connector label as an attribute.  This will allow this connector to have varying labels across block instances.  The connector type must still be defined separately.
<span class=cmdPrompt>MUlti</span> Specify that you want to create multiple connectors with the same base.
<span class=cmdPrompt>Group</span> Creates a group header, used to label groups of connectors.
<span class=cmdPrompt>End</span> Ends block creation.
<span class=cmdPrompt>Undo</span> Undoes the creation of the previous connector.

## Multiples
![[MakePanelMults.png|FloatRight]]
<span class=cmdPrompt>Specify label base:</span> Specify the part of the connector labels that you want to be common among the multiple connectors.
<span class=cmdPrompt>From #:</span> Specify the starting number (or letter).
<span class=cmdPrompt>To #:</span> Specify the ending number (or letter).
<span class=cmdPrompt>Numbers as [Prefix/Suffix] <Suffix>:</span> Specify if the numbers (or letters) should be placed before or after the label base.
<span class=cmdPrompt>Specify Connector type:</span> Specify the connector type.  This is the text that will go within the connector.
{{note(text:You aren't limited to numbers for incrementing.  You can specify letters, but only one, so you can make "COM-A" - "COM-G".|maxwidth:50%)}}



## Group
![[MakePanelGroups.png|FloatRight]]
<span class=cmdPrompt>Specify the group heading label:</span> Specify a group label.  The group label will occupy the space of a connector.
Unlike the card option in MakeGear, you do not start and end groups,
you simply create headers for each section, and proceed to build the connectors as normal.


---

# MakePlanRoom Command


# MakePlanRoom
Create room boundary definitions within a Plan/RCP drawing



![[MakePlanRoom-Results.png|FloatRight]]
Create room definitions for use in Plan/RCP drawings,
in which will be placed device instances from PutDevice.
These room definitions are used by MakeRiserFromFloorplans to create riser drawings.


## Procedure

	
		- Draw a room
		- Specify the room information
		- Place the room information box
	




## Draw a room
Rooms may be drawn as simple rectangles, or as more complex polygons.
	<dl>
		<dt>Rectangular</dt>
		<dd>
			<dl>
				<dt><span class=cmdPrompt>Specify first corner or [Polygon/Select]:</span></dt>
				<dd>Specify one corner of the room definition,
				or type <span class=cmdPrompt>Polygon</span> to change to a polygon creation method.
				</dd>

				<dt><span class=cmdPrompt>Specify opposite corner or [Undo]:</span></dt>
				<dd>Specify the opposite corner of a rectangular room,
				or type <span class=cmdPrompt>Undo</span> to undo the last point selection and re-select it.</dd>
			</dl>
		</dd>

		<dt>Polygonal</dt>
		<dd>
			<dl>
				<dt><span class=cmdPrompt>Specify first point or [Rectangle/Select]:</span></dt>
				<dd>Specify the first point of the polygonal room outline,
				or type <span class=cmdPrompt>Rectangle</span> to change to a rectangle creation method.</dd>

				<dt><span class=cmdPrompt>Specify next point or [Undo/End]<End>:</span></dt>
				<dd>Keep specifying points of the room.  When you are done,
				type <span class=cmdPrompt>End</span> or press <span class=keyboardKey>Enter</span> to close the polygon.</dd>
				<dd>Type <span class=cmdPrompt>Undo</span> to remove the last selected point from the room outline.</dd>
			</dl>
		</dd>
		
		<dt>Select</dt>
		<dd>
			<dl>
				<dt><span class=cmdPrompt>Select a closed polyline to turn into a room:</span></dt>
				<dd>Select a closed polyline.  The selected polyline will be analyzed relative to the other rooms, and will be converted into a room.
				The selected polyline will be deleted.
				</dd>
			</dl>
		</dd>
	</dl>

You cannot select a point within an existing room,
or select points such that an existing room's point ends up within this room.
This is important, because devices must only be placed within one room.
If the rooms were to overlap, it could become unclear in which room the device belongs.

The current room creation method is stored within the floorplan drawing,
so it will be recalled each time you run MakePlanRoom.


## Specify the room information
![[MakePlanRoom-Dialog.png|FloatRight]]

	The room information is entered via the "Plan Room Information" dialog:

	<dl>
		<dt><span class=cmdDialog>Floor Name/Number</span></dt>
		<dd>Enter the name/number of the floor.
		This is the floor on which the room is found.
		A single floorplan drawing may contain multiple floor's geometry.</dd>
		<dd>The floor name/number will be used in other places,
		EXACTLY AS ENTERED HERE, so you may want to carefully consider floor naming.</dd>

		<dt><span class=cmdDialog>Room Name</span></dt>
		<dd>Enter the name of the room.</dd>

		<dt><span class=cmdDialog>Room Number</span></dt>
		<dd>Enter the room number.  This can contain any character, not just numbers.</dd>
	</dl>



The Floor Name/Number, Room Name, and Room Number will be combined to create a block name for the room boundary, in the following format:


	<span style="margin-left: 4em;">"AVG_ROOM_[Floor]~[RoomName]~[RoomNum]"</span>


Room boundary blocks must be named uniquely, so if the entered information creates a block name which already exists,
an alert will be shown to tell you as much.


The Room Name and Room Number will be combined during the riser creation process in the following format:

<span style="margin-left: 4em;">"ROOMNAME [ROOMNUMBER]"</span>
This will be used to label the room on the riser drawing.



## Place the room information box
Specify a location for the room's information box.
You can place this box within the boundary of the room, or outside.
If you place the box outside of the room boundary, a line will be created to link them together.



## Things to keep in mind while working with room boundary definitions

	
		- Never rename a room boundary definition block.  This will only cause problems during scanning.
		- Take great care when moving room boundary definitions.
		The creation code checks placement of points and compares to the existing rooms,
		but moving the rooms, no check is done.
		If rooms overlap, you may have problems during the scanning process.
		- If the room on the floorplan's shape or size changes, you will need to carefully block edit the block to change it's outline.
		This is advanced level stuff, you might want to ask Jacob for help.
	


## Things you may want to do with room boundary definitions

	
		- Edit an existing plan room's information.
		- Create riser drawings from the plan rooms and devices.
		- Fill the room with speakers
	

	If you've created room definitions for a floorplan, and require the same for RCP drawings,
	you should copy the existing room definitions.


---

# MakePlanRoomLabel Command


# MakePlanRoomLabel
`= this.blurb `



More documentation of the MakePlanRoomLabel Command


---

# MakePlinth Command


# MakePlinth
Create a plinth for a number of racks




---

# MakeRack Command


# MakeRack
Select and place a rack block for rack elevation drawing

---
## Procedure
- #Specify a rack name and select a rack
- #Set the rack's settings and labels
- #Place the rack in modelspace
---
### Specify a rack name and select a rack
![[MakeRack-Dialog.png|FloatRight]]Set a unique name for the rack, and select the rack style, height, and depth,
using the Rack Selector dialog.

<span class=cmdDialog>Name</span>
>Specify a name for the rack.
>This must be unique among all block names in the current drawing.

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
>If rear mounting is active, the rack will be drawn with an additional "Rear Mounting" section, and constrained rack gear placement will use the rear RU positions as legal options.

---
### Place the rack in modelspace
![[MakeRack-Results.png|FloatRight]]
Place the rack in modelspace.
Upon placing the rack, it will have it's details added to it,
as per your settings in the previous dialog.

---
## Things you probably want to do with the rack drawing
- Put gear into the rack
- Change the settings of a placed rack
- Create power distribution in the rack
- List the gear in a rack

---
## Related Commands
```dataview
LIST FROM "AutoCAD Command Reference" where contains(categories, this.categories[0])
```



---

# MakeRiserFromFloorplans Command


# MakeRiserFromFloorplans
Create riser drawings from data found in floorplan drawings ^a6a913

>[!NOTE]
>This command requires that this drawing be part of a DeviceManager project.

>[!NOTE]
>SetDrawingScaleType will be automatically run if needed at the start of the command.

## Procedure

- #Scan the local AV-000 drawing for DeviceManager device definitions
- #Set a riser level for each device type
	- #Editing Riser Levels
- #Get some floorplan files
- #Scan the floorplan drawings for all rooms and devices
- #Merge the data from the floorplan scans with previously scanned data in the riser drawing
- #Organize rooms by floor
- #Create the riser drawing


## Scan the local AV-000 drawing for DeviceManager device definitions
This drawing's directory will be searched for an AV-000 - General drawing, and it will be scanned for device definitions.
It is not possible to run this command in a drawing that isn't part of a device manager project.
The device definition information is vital for this tool to work.


## Set a riser level for each device type
![[MakeRiserFromFloorplans-DeviceLevelEditor-Dialog.png|FloatRight]]Each **DeviceManager** device type MUST have a riser level set.
This level will be used to determine the vertical position of every instance of that device type in the riser drawing.

>[!BUG]
>The riser level should be set in DeviceManager

<span class=cmdDialog>Device</span>
>Select one or more devices from this listbox

<span class=cmdDialog>Level</span>
>Select a level from this dropdown list

<span class=cmdDialogButton>Edit Levels</span>
>A collection of levels are available by default, but they can be edited by clicking this button

<span class=cmdDialogButton>OK</span>
>Upon accepting all device level settings (and assuming that all devices have a level set), the riser and device levels will be stored within the riser drawing for later use.


### Editing Riser Levels
![[MakeRiserFromFloorplans-RiserLevelEditor-Dialog.png|FloatRight]]Riser levels are broken into 3 major areas:
- Ceiling
- Wall
- Floor

Each major area can have a number of levels within it.
The idea is that there is going to be a base level, like the "Floor".
Then, for any of the levels within the "Floor" area, their position is an offset from the base level.
In the example to the right, the level "Receptacle" is 2 "levels" above the "Floor" base level.
A "level" is equivalent to 0.5 units.

Each major area has the same buttons to perform the same basic operations on the levels within:

<span class=cmdDialogButton>Add</span>
>Add a new level.  Provide a new level name (must be unique across all major areas), and a position.

<span class=cmdDialogButton>Edit</span>
>Edit the currently selected level. You are able to change the level's name and/or position.

<span class=cmdDialogButton>Delete</span>
>Delete the currently selected level.


---
## Get some floorplan files
![[MakeRiserFromFloorplans-DrawingSelector-Dialog.png|FloatRight]]In order to extract room and device information from floorplan files, the tool will need to know what floorplan files you want to scan.

<span class=cmdDialogButton>Add</span>
>A standard file selection dialog will appear, allowing you to select the floorplan .dwg files

<span class=cmdDialogButton>Delete</span>
>Clicking this will remove the currently selected file from the list

>[!TODO]
>#todo The floorplan files selection ought to be done through the Project Information Command.
>Though, probably almost all of this command should be

The files to be scanned MUST live in the same folder as the riser drawing, and should NOT be renamed after they've been used for a scan.

Upon clicking <span class=cmdDialogButton>OK</span>, the list of files will be stored within the riser drawing for later use.

## Scan the floorplan drawings for all rooms and devices
All floorplan files selected in the previous step will be opened and read to extract the following data:

- PlanRoom definition's Handle, along with the floor and room name/number information.
- Device instances' Handle, along with the device Tag and ID, and the handle of the room it was found within.

The floorplan files should not be open during this process, as that may result in inconsistent data.
The user doesn't need to do anything at this stage.

## Merge the data from the floorplan scans with previously scanned data in the riser drawing
![[MakeRiserFromFloorplans-DataMergeReport-Dialog.png|FloatRight]]
All data imported from the floorplan scan will need to be merged with existing scanned data which has been stored in the riser drawing.
The following discrepancies are being looked for, and you will be made aware of these changes:

- New rooms - Will be added to the end of their floor.
- Deleted rooms - Will be removed from their floor.
- New Devices - Will be added to the end of their room.
- Deleted Devices - Will be removed from their rooms.
- #todo what else does the DataMerge report report?

Upon accepting all data merges, the data will be completely merged, and stored within the riser drawing for later use.

## Organize rooms by floor
![[MakeRiserFromFloorplans-RoomOrganization-Dialog.png|FloatRight]]The rooms which were imported from the floorplan drawing will have been organized by floor,
and after that, I believe they will be in the order in which they were created in the floorplan drawing.
This is almost certainly not the order in which you want them.

Select rooms in the <span class=cmdDialog>Rooms</span> listbox, and use the <span class=cmdDialogButton>Up</span> and <span class=cmdDialogButton>Down</span> buttons to move them around.
By organizing the rooms from top-to-bottom in this list,
you are defining the left-to-right ordering of rooms by floor during riser creation.

Upon clicking <span class=cmdDialogButton>OK</span>, the room ordering will be stored within the riser drawing for later use.


## Organize rooms by drawing
![[MakeRiserFromFloorplans-RiserDwgOrg1.png|FloatRight]]Your next step is to define riser drawings in terms of what rooms you need to see on each.

Use the <span class=cmdDialogButton>Add</span> button to create a new drawing definition.

Use the <span class=cmdDialogButton>Edit</span> button to edit an existing drawing.

Use the <span class=cmdDialogButton>Delete</span> button to remove a drawing from the list.

Upon clicking <span class=cmdDialogButton>OK</span>, the drawing organization will be stored within the riser drawing for later use.


![[MakeRiserFromFloorplans-RiserDwgOrg2.png|FloatRight]]
The specific complement of rooms for a drawing are edited here.

Use the <span class=cmdDialog>Floors</span> & <span class=cmdDialog>Rooms</span> list to select the desired room.
Use the <span class=cmdDialogButton>></span> button to add a selected room to the current drawing list.
Use the <span class=cmdDialogButton>&lt;</span> button to remove the currently selected room from the current drawing list.
Use the <span class=cmdDialogButton>Up</span> & <span class=cmdDialogButton>Down</span> buttons to change the order of rooms in this drawing.



## Create the riser drawing
Your riser drawings will be created from the scanned information:

- Each floor will be created separately, starting at (0, 0), and continuing upward by multiples of 30 units.

If you are planning on performing more scans after you alter the riser drawings,
it would be a good idea to move your riser drawings out of the way from where new ones will be created.

- Rooms will be created in the order specified earlier.

- Devices will be placed at their proper level, according to the settings specified earlier in the command.

Devices are created as if they were placed through PutDevice,
with all device settings turned off.
You are able to run ChangeDeviceSettings, and select the devices,
and add any information (from DeviceManager definitions) that you want.


- Everything can be moved, stretched, copied around as necessary.

![[MakeRiserFromFloorplans-Results.png|Full]]


---

# MarkPanelCorner Command


# MarkPanelCorner
`= this.blurb `



More documentation of the MarkPanelCorner Command


---

# MechCount Command


# MechCount
Count WB mechanical blocks

---

![[MechCount-Results.png|FloatRight]]Count mechanical blocks placed through the following commands:
- BoltPutter
- PutShackle
- PutLink
- PutSling
- PutTurnbuckle
- RiggingStack
- RiggingStack3d	
The compiled count will be output to a text file.

---

# MechMember Command


# MechMember
Select and place a mechanical member in 3D

---
## Procedure
- #Select and configure the specific member type you would like to use
- #Place the member into modelspace.
- Set the member's length.

---
### Select and configure the specific member type you would like to use
![[MechMember-Dialog.png|FloatRight]]Each member type uses a very similar dialog, with the member properties being the only difference across member type.

<span class=cmdDialog>Member Type</span>
>Select from the following member types:
>>- #Unistrut
>>- #HSS-Rect
>>- #HSS-Round
>>- #Angle Iron
>>- #C-Channel
>>- #I-Beam
>>- #Pipe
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


---

# MissingLayouts Command


# MissingLayouts
Let the user know if there are frames without layouts



![[MissingLayoutsResults.png|FloatRight]]
Occasionally, you may realize that you have a mis-match between the number of frame,
and the number of layouts in a drawing.
When that happens, won't you be happy to have MissingLayouts at your disposal?
Lists the following things:

	- Any layouts without a matching named frame.
	- Any named frames without a matching layout.



---

# MrClean Command


# MrClean
Clean a drawing, explode all, purge, etc



Sometimes, we receive a request to have our drawings sent to others.
We don't want to send them our layers or blocks, so it would be nice to be able to clean out the drawing.

The following steps are taken immediately upon starting MrClean:

- For each layout, and ModelSpace:
	
		- For each object:
			
				- Set the object's colour to "ByLayer".
				- Set the object's layer to "0".
				- If the object is a block, explode the block and clean each of the sub-objects.
				- If the object is a polyline, explode it to lines.
			
		
	

- Purge all unused elements from the drawing.  Twice.



The end goal is that all objects in the drawing will be on layer "0", everything's colour set to ByLayer, no blocks or polylines exist in the block.

Upon completion, you will get an alert that says "Mr Clean has finished his work".


---

# MultiCable Command


# MultiCable
Draw multiple cables at once



![[CableTypePicker.png|FloatRight]]Draw multiple cables in a buss for a functional drawing.  You may also be looking for SingleCable.
First, select the type of cable that is required.  This controls the layer on which the cable will be drawn.
{{devNote(text:This list of cable layers must be revisited)}}



![[MultiCables.png|FloatRight]]
Multi-cables are drawn by selecting all the outputs (or inputs) on one end, then selecting all the inputs (or outputs) on the other end, then setting the cable landing distances.

## Normal Operation
<span class=cmdPrompt>Select outputs:</span> Select the first output, or input.
<span class=cmdPrompt>Select outputs or [Multi/Undo]:</span> Select the outputs, or inputs, at one end.  You can select either outputs or inputs, but make sure that you select all the same 'put'.
Keep selecting points on one side until you have all the points you need, then press <span class=keyboardKey>Enter</span> or <span class=keyboardKey>Space</span> to end the current selection.

<span class=cmdPrompt>Select inputs or [Bubble]:</span> Select the first input, or output, or select the center of an existing bubble, or <span class=cmdPrompt>Bubble</span> to create a new bubble.
<span class=cmdPrompt>Select inputs or [Multi/Undo]:  - 11 left.</span> Select the inputs, or outputs, at the other end.
The command prompt will show how many points are left to select.
You can select either inputs or outputs, but make sure that you select all the same 'put'.
You can even select the same 'put' as the previous side.
Keep selecting points on one side until you have all the points you need, then press <span class=keyboardKey>Enter</span> or <span class=keyboardKey>Space</span> to end the current selection.
<span class=cmdPrompt>Set the horizontal landing point for these connectors or [Length]:</span> Set the horizontal landing point for the first set of connectors.
<span class=cmdPrompt>Set the horizontal landing point for these connectors or [Length]:</span> Set the horizontal landing point for the second set of connectors.
<span class=cmdPrompt>Set the vertical leg length:</span> Set the vertical leg length to the top run.


## Options
<span class=cmdPrompt>Multi</span> Select the Multi option to specify that you want to select # connectors beneath the last point selected.  These multiple connectors will be the standard connector spacing apart.
<span class=cmdPrompt>Undo</span> Undoes the last point added to the current set of connectors.  You cannot undo past the start of the current side.
<span class=cmdPrompt>Bubble</span> Only available during the first point selection on the second side.  Places a bubble at the next selected location.  Also asks for a matching bubble to be placed.  Cable drawing continues.
<span class=cmdPrompt>Length</span> Changes the landing mode to Length, where the distance from the cursor to the first point in the set is used as the landing length for all cables on this side.
<span class=cmdPrompt>Point</span> Changes the landing mode to Point, where the X component of the current cursor location is used as the x-component for the landing point for all cables on this side.

---
## MultiCables and Bubbles
{{note(text:Bubbles require functional frames)}}
There are 2 ways of traversing bubbles with MultiCables, and depending on the method chosen, the steps for cable creation may be different.
- Selecting the center of a bubble as the first "input".
	- Upon selecting the bubble center, the landing lengths on this side of the bubble will be set.
	- Then, the screen will jump to the matching bubble, inputs will be selected, and then the landing lengths will be set on the new side of the bubble.

- Placing a bubble using <span class=cmdPrompt>Bubble</span>.
	- Upon placing the bubble, a matching bubble must be placed.  Usually in a different funcFrame.
	- Now, the most disorienting thing ever happens, the screen jumps back to the first bubble, in order that the first set of landing lengths can be set.
	- More confusion, as the screen jumps BACK to the new bubble, to allow the inputs to be selected.
	- Set the landing lengths on the new side.


---
## Behind the scenes 
#todo this should be in a separate file, but also merged with the same in SingleCable Command
SingleCable and MultiCable objects are simple polyline entities on an Aligned Vision Group cable layer.
Until they are labelled, or routed through a reference bubble, in which case, shit gets heavy.

- A cables which is labelled will have an association with the label block objects which were created.  This allows other tools to know which labels belong to which cables.
- Each half of a cable which is routed through a reference bubble will have an association with each other, as well as the bubble.  This allows other tools to know which cables are paired together.

Because of these reasons, there are a number of things to keep in mind while working with cables:

- Never copy a cable which has been labelled.  This will cause duplicate associations, and unpredictable behaviour when trying to label the new, "unlabelled" cables.  Use FuncCopy instead.
- Never copy a cable which goes through a bubble.  Even if you copy both ends, it's still asking for trouble.  Use FuncCopy instead.
- Never delete one end of a cable that goes through a bubble.  This creates a "broken cable", as the leftover cable has a reference to a deleted object.  Delete both cables at once.
- Never attempt to change the bubble through which a cable is routed.


---
## Things you probably want to do to the cables

- LOOP / DeLoop.
- Apply labels.
- Find or fix broken cables.
- Find unlabelled cables.


---
## Multi-Cable Trivia

- If only one output is selected, Multicable is just a different kind of SingleCable
- If you select an input, and use <span class=cmdPrompt>Multi</span>, press <span class=keyboardKey>Enter</span>, then select the next connector down,
<span class=cmdPrompt>Multi</span> again, and stretch out straight, you've basically created JumperCables.


---

# N Command


# N
Notes layer control



Sets the current layer to the layer "AVG_Instructions", a light-blue (or white in older drawings) non-plot notes layer.
Also places any items in the selection set onto the layer "AVG_Instructions".


---

# NewFrameSpacing Command


# NewFrameSpacing
`= this.blurb `



More documentation of the NewFrameSpacing Command


---

# NewLayoutRenamer Command


# NewLayoutRenamer
Rename newly created layouts



When you copy a layout, "AV-301a", for example,
the new layout will be created with the name "AV-301a (2)".
It is incredibly useful to be able to copy layouts,
and being able to rename them quickly would be helpful,
but layout names aren't accessible with the built-in find-&-replace tool in <a href="http://usa.autodesk.com/adsk/servlet/index?siteID=123112&id=1109794">
AutoCAD</a>.


NewLayoutRenamer allows for quick renaming of new layouts created by copying.

## Procedure

	- 
		<dl>
			<dt><span class=cmdDialog>Provide the old number</span></dt>
			![[NewLayoutRenamer-OldName.png|FloatRight]]
			<dd>Supply the contents in the newly created layout(s)'s name that you want to replace.
			Ignore the trailing " (2)", as the renaming tool will take care of it.</dd>
			<dd>In the example above, you could supply "1", if you were planning on renaming to "AV-302a",
			or "a" if you were planning on renaming to "AV-301b".</dd>
		</dl>
	

	
	- 
		<dl>
			<dt><span class=cmdDialog>Provide the new number</span></dt>
			![[NewLayoutRenamer-NewName.png|FloatRight]]
			<dd>Supply the contents that you would like to use instead of the previous provided value in the newly created layout names.</dd>
			<dd>In the example above, you would now supply "2", if you were planning on renaming to "AV-302a",
			or "b" if you were planning on renaming to "AV-301b".</dd>
		</dl>
	

	- Upon accepting the new number, all applicable layouts will be renamed according to the values provided.


This command is most useful in batch situations:

	- Lay out functional frames in a grid,
			with drawing numbers incrementing by row, and letter by frame, which is the default mode.
	- Set up the first viewport on the first layout to be looking at the frame in the bottom-left, "AV-301a".
	- Copy the layout "AV-301a" to the end.
	- Use NewLayoutRenamer to rename "a" to "b"
	- Use PanRightSmall in the viewport in the new layout to move to the next frame over.
	- Repeat steps 3-5, moving up the alphabet, to create all "AV-301x" drawings.
	- Select all AV-301a drawings, and copy to the end.
	- Use NewLayoutRenamer to rename "301" to "302".
	- Go through all the "AV-302" drawings, and use PanUpSmall to move them up to the next row.
	- Repeat steps 7-9 to create all drawings.
	- Use DNameFix and GetInfoForLayout on each layout to sync information with the frames.



---

# NewProject Command


# NewProject
Start a new project, copy folders from default location




---

# NextLaserItem Command


# NextLaserItem
`= this.blurb `



More documentation of the NextLaserItem Command


---

# NoPlot Command


# NoPlot
Set a collection of layers to not plot



## Use
		It may be useful to be able to set a selected object's layer's plot setting OFF.


## Procedure
		<span class=cmdPrompt>Select objects whose layer you don't want to plot:</span>
		<span class=cmdPrompt>Select objects:</span> - Select the object(s) whose layer's plot setting you would like turned off.  
		If there is an active selection at the start of this command,
		that selection will be used instead of asking the user for a new selection.
		
		Regardless of how the selection is obtained, each selected object's layer's plot setting will be turned on.
		
		
		Opposite of the command DoPlot
		Tangentially similar to the command SwapPlot


---

# NoteBox Command


# NoteBox
`= this.blurb `

Similar to AlertBox, but on a non-plotting layer

![[NBox-Results.png|FloatRight]]
It is often useful to be able to make notes for yourself or others in the drawing.
These notes often involve many objects in the drawing,
so it is helpful to be able to draw a box around those objects.


The **NBox** command will ask you to draw a rectangle,
and then ask for a label for the note box.
The box and text will be created on the non-plot notes layer.
The text height and width of the polyline will be set based upon the height of the drawn rectangle,
so the relative sizes are always reasonably appropriate.


---

# ObjectMass Command


# ObjectMass
Get a 3d Solid's mass, given a selected material



## The ObjectMass dialog
![[ObjectMass-Dialog.png|FloatRight]]

	<dl>
		<dt><span class=cmdDialog>Units</span></dt>
		<dd>Changes the units being used for the calculations.
		<dl>
			<dt><span class=cmdDialog>Imperial</span></dt>
			<dd>Assumes that the drawing's base unit is the Inch.</dd>
			<dd>Density is stored in lbs/ft&#179;.</dd>
			<dd>Weight is calculated in lbs.</dd>

			<dt><span class=cmdDialog>Metric</span></dt>
			<dd>Assumes that the drawing's base unit is the Millimeter.</dd>
			<dd>Density is stored in kg/m&#179;.</dd>
			<dd>Weight is calculated in kg.</dd>
		</dl>
		</dd>

		<dt><span class=cmdDialog>Material</span></dt>
		<dd>
			<dl>
				<dt><span class=cmdDialog>Category</span></dt>
				<dd>Select the category of material.</dd>

				<dt><span class=cmdDialog>Material</span></dt>
				<dd>Select the specific material type.</dd>

				<dt><span class=cmdDialog>Density</span></dt>
				<dd>The selected material's density will be displayed here.</dd>
			</dl>
		</dd>

		<dt><span class=cmdDialog>Objects</span></dt>
		<dd>
			<dl>
				<dt><span class=cmdDialogButton>Select</span></dt>
				<dd>Clicking this will send you out to modelspace,
				in order to select 1 or more 3dSolids to analyze.</dd>

				<dt><span class=cmdDialog>Volume</span></dt>
				<dd>The selected object's combined volume will be displayed here.</dd>

				<dt><span class=cmdDialog>Mass</span></dt>
				<dd>The selected object's combined mass will be displayed here.</dd>
			</dl>
		</dd>

		<dt><span class=cmdDialogButton>Close</span></dt>
		<dd>Close the ObjectMass dialog.</dd>
	</dl>


---

# ODCLPrep Command


# ODCLPrep
`= this.blurb `



More documentation of the ODCLPrep Command


---

# OffAll Command


# OffAll
Turn all layers off



## Use
		It may be useful to turn off all layers in a drawing.



## Procedure
		Immediately turns off all layers in the drawing.
		Opposite of the command OnAll


---

# OldCoFrameSpacing Command


# OldCoFrameSpacing
`= this.blurb `



More documentation of the OldCoFrameSpacing Command


---

# OnAll Command


# OnAll
Turn all layers on



## Use
		It may be useful to turn on all layers in a drawing.



## Procedure
		Immediately turns on all layers in the drawing.
		Opposite of the command OffAll


---

# OutputSettings Command


# OutputSettings
`= this.blurb `



More documentation of the OutputSettings Command


---

# PanDownLarge Command


# PanDownLarge
Pan Down Large



## Use
		Panning around functional drawings, especially larger projects, can be confusing and time consuming.
		PanDownLarge pans the current view down by the large vertical panning distance.
		Originally designed for quickly panning viewports between functional frames.


## Procedure
		When PanDownLarge is run, the current view will be immediately panned down.
		The default large vertical panning distance is 150 units, or the default vertical distance between 5 functional frames.
		The default value can be changed using PanSetup.


---

# PanDownSmall Command


# PanDownSmall
Pan Down Small



## Use
		Panning around functional drawings, especially larger projects, can be confusing and time consuming.
		PanDownSmall pans the current view down by the small vertical panning distance.
		Originally designed for quickly panning viewports between functional frames.


## Procedure
		When PanDownSmall is run, the current view will be immediately panned down.
		The default small vertical panning distance is 30 units, or the default vertical distance between adjacent functional frames.
		The default value can be changed using PanSetup.		


---

# PanelConnectorInventory Command


# PanelConnectorInventory
`= this.blurb `



More documentation of the PanelConnectorInventory Command


---

# PanelConnectorInventoryByFrame Command


# PanelConnectorInventoryByFrame
`= this.blurb `



More documentation of the PanelConnectorInventoryByFrame Command


---

# PanelManager Command


# PanelManager
Display a modeless dialog with panel launching buttons



{{note(text:All panel commands must be run from a drawing started from the "AVG PANEL MAKER.dwt" file.)}}
![[PanelManager-Dialog.png|FloatRight]]
Displays a floating dialog that contains buttons which launch the {{categoryLink(category:Panel)}} commands.
Click any of the follwing buttons to get to the panel command:
	<dl>
		<dt>{{button(text:New Panel</dt>
		<dd>{{cmdDesc(cmdName:PNew)}}</dd>

		<dt>{{button(text:Configure Panel</dt>
		<dd>{{cmdDesc(cmdName:PConfig)}}</dd>

		<dt>{{button(text:Rotate Panel</dt>
		<dd>{{cmdDesc(cmdName:Protate)}}</dd>

		<dt>{{button(text:Add Custom Conn.</dt>
		<dd>{{cmdDesc(cmdName:AddCustomConnector)}}</dd>
		
		<dt>{{button(text:Move Connectors</dt>
		<dd>{{cmdDesc(cmdName:PConnMove)}}</dd>

		<dt>{{button(text:Rotate Connectors</dt>
		<dd>{{cmdDesc(cmdName:PConnRotate)}}</dd>

		<dt>{{button(text:Delete Connectors</dt>
		<dd>{{cmdDesc(cmdName:PConnDelete)}}</dd>

		<dt>{{button(text:Clone Panel</dt>
		<dd>{{cmdDesc(cmdName:PClone)}}</dd>

		<dt>{{button(text:Rename Panel</dt>
		<dd>{{cmdDesc(cmdName:PRename)}}</dd>

		<dt>{{button(text:Label Panel</dt>
		<dd>{{cmdDesc(cmdName:PPLabel)}}</dd>

		<dt>{{button(text:Label Connectors</dt>
		<dd>{{cmdDesc(cmdName:PCLabel)}}</dd>

		<dt>{{button(text:Create Links</dt>
		<dd>{{cmdDesc(cmdName:PLink)}}</dd>

		<dt>{{button(text:Clear Engraving</dt>
		<dd>{{cmdDesc(cmdName:PClear)}}</dd>

		<dt>{{button(text:Prep for Laser</dt>
		<dd>{{cmdDesc(cmdName:PLaser)}}</dd>
	</dl>


---

# PanLeftLarge Command


# PanLeftLarge
Pan Left Large



## Use
		Panning around functional drawings, especially larger projects, can be confusing and time consuming.
		PanLeftLarge pans the current view left by the large horizontal panning distance.
		Originally designed for quickly panning viewports between functional frames.


## Procedure
		When PanLeftLarge is run, the current view will be immediately panned left.
		The default large horizontal panning distance is 170 units, or the default horizontal distance between 5 functional frames.
		The default value can be changed using PanSetup.


---

# PanLeftSmall Command


# PanLeftSmall
Pan Left Small



## Use
		Panning around functional drawings, especially larger projects, can be confusing and time consuming.
		PanLeftSmall pans the current view left by the small horizontal panning distance.
		Originally designed for quickly panning viewports between functional frames.


## Procedure
		When PanLeftSmall is run, the current view will be immediately panned left.
		The default small horizontal panning distance is 34 units, or the default horizontal distance between adjacent functional frames.
		The default value can be changed using PanSetup.


---

# PanRightLarge Command


# PanRightLarge
Pan Right Large



## Use
		Panning around functional drawings, especially larger projects, can be confusing and time consuming.
		PanRightLarge pans the current view right by the large horizontal panning distance.
		Originally designed for quickly panning viewports between functional frames.


## Procedure
		When PanRightLarge is run, the current view will be immediately panned right.
		The default large horizontal panning distance is 170 units, or the default horizontal distance between 5 functional frames.
		The default value can be changed using PanSetup.


---

# PanRightSmall Command


# PanRightSmall
Pan Right Small



## Use
		Panning around functional drawings, especially larger projects, can be confusing and time consuming.
		PanRightSmall pans the current view right by the small horizontal panning distance.
		Originally designed for quickly panning viewports between functional frames.


## Procedure
		When PanRightSmall is run, the current view will be immediately panned right.
		The default small horizontal panning distance is 34 units, or the default horizontal distance between adjacent functional frames.
		The default value can be changed using PanSetup.


---

# PanSetup Command


# PanSetup
Set up the semi-auto pan distances



## Use
		Panning around functional drawings, especially larger projects, can be confusing and time consuming.
		There are a number of {{categoryLink(category:Panning)}} tools which can simplify this process, and PanSetup is where the panning distances are set up.



## Procedure
		At each prompt, set the distance by either typing it at the prompt, or picking points in modelspace,
		or press <span class=keyboardKey>Enter</span> to accept the previous setting:
		
			- <span class=cmdPrompt>Specify the small horizontal pan distance or <34>:</span>
			- <span class=cmdPrompt>Specify the large horizontal pan distance or <170>:</span>
			- <span class=cmdPrompt>Specify the small vertical pan distance or <30>:</span>
			- <span class=cmdPrompt>Specify the large vertical pan distance or <150>:</span>
		
		
		The distances set in PanSetup are used in the {{categoryLink(category:Panning)}} tools.


---

# PanUpLarge Command


# PanUpLarge
Pan Up Large



## Use
		Panning around functional drawings, especially larger projects, can be confusing and time consuming.
		PanUpLarge pans the current view up by the large vertical panning distance.
		Originally designed for quickly panning viewports between functional frames.


## Procedure
		When PanUpLarge is run, the current view will be immediately panned up.
		The default large vertical panning distance is 150 units, or the default vertical distance between 5 functional frames.
		The default value can be changed using PanSetup.


---

# PanUpSmall Command


# PanUpSmall
Pan Up Small



## Use
		Panning around functional drawings, especially larger projects, can be confusing and time consuming.
		PanUpSmall pans the current view up by the small vertical panning distance.
		Originally designed for quickly panning viewports between functional frames.


## Procedure
		When PanUpSmall is run, the current view will be immediately panned up.
		The default small vertical panning distance is 30 units, or the default vertical distance between adjacent functional frames.
		The default value can be changed using PanSetup.


---

# PartsManager Command



# PartsManager Command
---

![[PartsManagerDialog.png]]
This dialog is the main landing point for creating and editing --> Parts <--


# Browsing
## Search
The list of available selectable prats is always limited based upon the contents of the search field. Only parts whose combined Manufacturer, Model, and Description contain the search field will be displayed.

## Manufacturer
The list of manufacturers of parts that match the current search field. Selecting a manufacturer will update the list of models.

## Model
The list of models that match the current search field. Selecting a model will set it as current, displaying that part's information in the Part Information section


# Part Information
## General
This is general information about the part, and how it is defined. This information will be disabled for any selection interface and will be used directly for creating the part as an accessory.

### Manufacturer
The selected part's manufacturer name. At this time on this dialog, the manufacturer name is fixed.

### Model
The selected part's model name. At this time on this dialog, the model name of a part is fixed.

### Description
A short description of the part. This will appear in many selection interfaces, and in GearLister.

### Notes
Notes about the part that don't belong somewhere else in the part information


## Physical
Information about the physical properties of the part.

### Width
The width of the part, as seen from the front
### Height
The height of the part
### Depth
The depth of the part.

The basic size properties of the part will be used for generic part placement.
All linear dimension style properties are stored with their unit, so the user will provide a dimension along with the units. 
- 12mm
- 1'4-1/2"
- 5 yards
If units are not provided, the system will assume you are providing the value in inches.
All tools that make use of these linear dimensions will know to scale the value appropriately for the drawing in which it is being placed.

### Weight
The weight of the part. This is used within LCDManage for the display weight and may be used in generic weight tabulating functions

All weight properties are stored with their unit, so the user will provide a value along with the units:
- 1200g
- 14kg
- 800lbs
If units are not provided, the system will assume you are providing the value in grams.
All tools that make use of the weight properties will know to scale the value appropriately for the drawing in which it is being placed.


## Rack-y stuff
### Is Rack
Check this box if the part you are defining is an equipment rack.

### Is Rack Mountable
Check this box if the part you are defining is natively rack-mountable. Checking the 'Is Rack Mountable' box will disable basic height and width properties, as this part is meant to be mounted into a rack. Provide the part's size information through the rack-mount size info

### Rack Width
Most parts are 'Full Width'. The logic of what to do with other values has not been fully explored or implemented at this time.

### Rack Units
The available rack units in the rack, or the height of the rack-mountable part.

### Rack Style
Meant to classify different rack parts into styles. Like the Middle Atlantic 'BGR', 'ERK', etc.

### Usable Depth
The usable depth of the Rack part

## Display / Mount
This section, due to overlap between display and mount information, is used for both types of part
### Is a Display
Check this box if the part being defined represents a mountable display
### Is a Mount
Check this box if the part being defined represents a display mount
### VESA Sizes
Lists the VESA sizes of the given part. This may be only one size if it's a display, but is likely to be many more if it's a mount

### Vesa Size
Enter the desired VESA size(s) that you want to add to the part. You may provide sizes in a couple of ways:
- 200x200 - A single size
- 200x200-800x800 - A range of sizes

### Delete VESA Size
Remove the currently selected VESA size from the list
### Add VESA Size
Adds the currently provided VESA size or range to the list of VESA Sizes

### VESA Offset (display only)
Provide a linear dimension that represents the distance from the center of the display to the center of the VESA pattern. Positive means that the VESA center is higher than the center of the display.

### Weight Capacity (Mount only)
Provide a weight value that represents the maximum capacity of the mount.


## Spec Sheet
FUTURE
This will allow the user to specify a spec sheet that represents the part.
FUTURE

## Power
### Wall Power (Idle)
### Wall Power (Typical)
### Wall Power (Max)
Provide a value in Watts.

### Heat (Idle)
### Heat (Typical)
### Heat (Max)
Provide a heat value in BTUs


## PoE Budget
### PoE Supply
Represents the amount of power (in Watts) that this part can provide over Power over Ethernet

### PoE Draw
Represents the amount of power (in Watts) that this part will consume over Power over Ethernet

## Blocks
There are a variety of blocks that will be collected into the part information. They represent the part in various contexts. Most of them are for FUTURE

### Func
The name of the functional block that represents the current part.
There is some allowance for creating a new part from here, though at this time, it runs a more experimental branch of code.


# Saving Changes
Whenever changes have been made to a part definition, the 'Save Changes' and 'Discard Changes' buttons will be activated. 'Save Changes' must be clicked to save any changes. 'Just Close' will only close the dialog without any saving.

# Using Parts
Parts are used in a number of ways:
- Create just part information from NewPart
- Create functional gear block along with parts with MakeGear / PutGear
- Update functional gear blocks with SwapGear / PushGear / PullGear
- Create rack drawing with MakeRack / PutRackGear
- Calculate power and heat load of groups of parts with PowerAndHeatLoadCalculator


---

# Patchbay Command


# Patchbay
Create a patch panel in model space for use in a functional drawing



![[PatchBayDialog.png|FloatRight]]

- Label - Provide a label for each of the In and Out side.
- In - Start # - Provide a starting number for the input side.
- In - # of Pts - Provide the number of patch points in total which are required.
- Out - Use In - Check this if the output should start at the same number as the inputs.
- Out - Start # - Provide a starting number for the output side, if "Use In" is unchecked.
- Normalling Type - Select a normalling type from the drop-down.
	
	- Thru - 
	- Half-Normal - 
	- Full-Normal - 
	

- Layer - Select the layer on which the normalling lines should be created.
- Continue - Offsets the placement point by 1 connector spacing, allowing you to select the last patch point on a previous patchbay, and the new ports will line up nicely.


![[PatchBay.png|FloatRight]]


---

# PatchBayEdit Command


# PatchBayEdit
Edit an existing master patchbay




---

# PatchClear Command


# PatchClear
Clear the labels from a patchbay block



## UseIt may be necessary to delete all labels on a patchbay,
				especially after using PatchClone.

			PatchClear will clear a patchbay block.


## Procedure
		<span class=cmdPrompt>Select the panel to clear:</span>Select a panel created with PatchNew,
			and all labels will be immediately deleted from the panel.
		


### Things you probably want to do to the patchbay
		
			
				- PatchNew - {{cmdDesc(cmdName:PatchNew)}}
				- PatchNormConfig - {{cmdDesc(cmdName:PatchNormConfig)}}
				- PatchLabConfig - {{cmdDesc(cmdName:PatchLabConfig)}}
				- PatchClone - {{cmdDesc(cmdName:PatchClone)}}
				- PatchRename - {{cmdDesc(cmdName:PatchRename)}}
				- PatchLabel - {{cmdDesc(cmdName:PatchLabel)}}
				- PatchExtractStrips - {{cmdDesc(cmdName:PatchExtractStrips)}}
			
		


---

# PatchClone Command


# PatchClone
Clone a patchbay block



## Use
		Patchbays are created as blocks.
		If you copy a patchbay block, and attempt to label it,
		any changes you make to the new patchbay will affect the old patchbay as well.  That's how blocks work.
		In order to copy the patchbay and create a new patchbay, you would have to copy the block definition and save it as a new block.
		PatchClone allows you to very quickly create a clone of a patchbay.


## Procedure
		
			
				- {{headerLink(text:Select the panel to clone|id:patchcloneselect)}}
				- {{headerLink(text:Provide a new name|id:patchclonenewname)}}
			
		
		
		<span class=cmdPrompt>Select the panel to clone:</span>Select a patchbay created with PatchNew.
		

		### Provide a new name
				![[PatchRename-Dialog.png|FloatRight]]
				You will be presented with the Patchbay Renamer dialog.

				<span class=cmdDialog>Old Name</span>Displays the name of the selected patchbay block.
				

				<span class=cmdDialog>Row 1 Tag</span> & <span class=cmdDialog>Row 2 Tag</span>
						Provide new tags	to compose a new block name.
						The new block name must be a unique block name in the current drawing.
				
				
				<span class=cmdDialog>New Name</span>Displays the newly composed block name.
				

				<span class=cmdDialogButton>OK</span>Accept the new name, clone the selected patchbay and name it according to the new name.
				

				<span class=cmdDialogButton>Cancel</span>Cancel the command, don't clone any patchbays.
				
						
		


### Things you probably want to do to the patchbay
		
			
				- PatchNew - {{cmdDesc(cmdName:PatchNew)}}
				- PatchNormConfig - {{cmdDesc(cmdName:PatchNormConfig)}}
				- PatchLabConfig - {{cmdDesc(cmdName:PatchLabConfig)}}
				- PatchRename - {{cmdDesc(cmdName:PatchRename)}}
				- PatchLabel - {{cmdDesc(cmdName:PatchLabel)}}
				- PatchClear - {{cmdDesc(cmdName:PatchClear)}}
				- PatchExtractStrips - {{cmdDesc(cmdName:PatchExtractStrips)}}
			
		


---

# PatchExtractLabel Command


# PatchExtractLabel
`= this.blurb `



More documentation of the PatchExtractLabel Command


---

# PatchExtractStrips Command


# PatchExtractStrips
Extract label strips from a patchbay block



## Use
		The entire purpose of creating patchbay blocks in the first place was to generate label strips.
		Those strips would be a pain to attempt to print from within the blocks,
		so PatchExtractStrips was created to make your life easier.


## Procedure

		
			
				- Select the patchbay blocks whose labels you would like extracted.
				- Arrange the extracted label strips and plot them.
			
		

		<span class=cmdPrompt>Select objects:</span>Select one or more patchbays created with PatchNew,
			and press <span class=keyboardKey>Enter</span>.
		

		### Arrange the extracted label strips and plot themThe selected patchbay blocks will have their label strips extracted and copied out 28.5 units to the right.
						These will now be composed of Polylines and MText entities, which can be moved, copied, and otherwise manipulated.
						Arrange the label strips together, and plot them to paper.
						
		


### Things you probably want to do to the patchbay
		
			
				- PatchNew - {{cmdDesc(cmdName:PatchNew)}}
				- PatchNormConfig - {{cmdDesc(cmdName:PatchNormConfig)}}
				- PatchLabConfig - {{cmdDesc(cmdName:PatchLabConfig)}}
				- PatchClone - {{cmdDesc(cmdName:PatchClone)}}
				- PatchRename - {{cmdDesc(cmdName:PatchRename)}}
				- PatchLabel - {{cmdDesc(cmdName:PatchLabel)}}
				- PatchClear - {{cmdDesc(cmdName:PatchClear)}}
			
		


---

# PatchLabConfig Command


# PatchLabConfig
Configure label options for a patchbay block



## Use
		Unlike panels,
		the patchbay labelling system is designed to allow the patchbays to have different number of rows of labels in the label strip.
		PatchLabConfig allows this property to be set for a patchbay before it can be labelled.
		


## Procedure
		
			
				- {{headerLink(text:Select the panel to edit label rows|id:patchlabconfigselect)}}
				- {{headerLink(text:Set the label rows in dialog|id:patchlabconfigdlg)}}
			
		

		<span class=cmdPrompt>Select the panel to edit label rows:</span>Select a patchbay created with PatchNew.
		

		### Set the label rows in dialog
				![[PatchLabConfig-Dialog.png|FloatRight]]

				<span class=cmdDialog># of Label Rows</span>Select the number of label rows you would like in the label strip for the selected patchbay.
				

				<span class=cmdDialogButton>OK</span>Accept the new row setting, and update the patchbay block.
							{{warning(text:Changing the number of rows in a patchbay block which already contains labels,
							will cause those labels to be deleted.)}}
				
					
		


### Things you probably want to do to the patchbay
		
			
				- PatchNew - {{cmdDesc(cmdName:PatchNew)}}
				- PatchNormConfig - {{cmdDesc(cmdName:PatchNormConfig)}}
				- PatchLabConfig - {{cmdDesc(cmdName:PatchLabConfig)}}
				- PatchClone - {{cmdDesc(cmdName:PatchClone)}}
				- PatchRename - {{cmdDesc(cmdName:PatchRename)}}
				- PatchLabel - {{cmdDesc(cmdName:PatchLabel)}}
				- PatchClear - {{cmdDesc(cmdName:PatchClear)}}
				- PatchExtractStrips - {{cmdDesc(cmdName:PatchExtractStrips)}}
			
		


---

# PatchLabel Command


# PatchLabel
Label connectors in a patchbay block



## Use
		![[PatchLabel-Results.png|FloatRight]]
		Patchbays are impossible to use if there are no labels.
			The PatchLabel command allows you to create labels strips for a patchbay block created with PatchNew.


## Procedure
		
			- Select a patch panel block created with PatchNew.
			- If the patch panel block has not had PatchLabConfig run on it, it the command will be run now.
			- {{headerLink(text:Select a starting and optional ending connector.|id:patchlabsel)}}
			- {{headerLink(text:Provide the label settings and contents.|id:patchlabsets)}}
		


		### Select a starting and optional ending connector
				Select the starting and ending connector.
		



		### Provide the label settings and contents

				### The PatchLabel dialog
						![[PatchLabel-Dialog.png|FloatRight]]
						You will be presented with the PatchLabel dialog.
							Configure the location and type of labels, based upon the selections.
				

				### The series label dialog
						![[PatchLabel-Dialog-Series.png|FloatRight]]
						If you selected "Series" label mode in the previous dialog,
							you will now be presented with the series label dialog.
							Configure how the series of connectors will be labelled.
				
		


---

# PatchLabelConfig Command


# PatchLabelConfig
Configure the number of label rows to be used on a selected patchbay




---

# PatchManager Command


# PatchManager
Display a modeless dialog with patchbay launching buttons



{{helpNode(
	header:## Use|
	contents:
		
		In order to simplify in the creation of audio or video patchbay labels,
		the PatchManager commands can create patchbay blocks, and label them.

		These commands are currently configured to work with <a href="http://whirlwindusa.com/catalog/patch-bays-and-punch-panels/audio/adc-pro-patch-patchbays">ADC</a> patchbays.
)}}

{{helpNode(
	header:### The PatchManager dialog|
	contents:
		![[PatchManager-Dialog.png|FloatRight]]
		Displays a floating dialog that contains buttons which launch the {{categoryLink(category:Patchbay)}} commands.
		Click any of the follwing buttons to get to the panel command:

		{{helpNode(
			header:{{button(text:New Patch Panel|
			contents:{{cmdDesc(cmdName:PatchNew)}}
		)}}
		
		{{helpNode(
			header:{{button(text:Configure Patch Normals|
			contents:{{cmdDesc(cmdName:PatchNormConfig)}}
		)}}
		
		{{helpNode(
			header:{{button(text:Configure Patch Labels|
			contents:{{cmdDesc(cmdName:PatchLabConfig)}}
		)}}
		
		{{helpNode(
			header:{{button(text:Clone Patch Panel|
			contents:{{cmdDesc(cmdName:PatchClone)}}
		)}}
		
		{{helpNode(
			header:{{button(text:Rename Patch Panel|
			contents:{{cmdDesc(cmdName:PatchRename)}}
		)}}
		
		{{helpNode(
			header:{{button(text:Label Patch|
			contents:{{cmdDesc(cmdName:PatchLabel)}}
		)}}
		
		{{helpNode(
			header:{{button(text:Clear Labelling|
			contents:{{cmdDesc(cmdName:PatchClear)}}
		)}}
		
		{{helpNode(
			header:{{button(text:Extract Label Strips|
			contents:{{cmdDesc(cmdName:PatchExtractStrips)}}
		)}}
	)}}


---

# PatchNew Command


# PatchNew
Create a new patchbay block



{{helpNode(
	header:## Procedure|
	contents:

		
			
				- Define the patchbay in the {{headerLink(text:New Patchbay dialog|id:newpbdlg)}}.
				- {{headerLink(text:Place the patchbay|id:pbplace)}} in modelspace.
				- Do {{headerLink(text:other things|id:otherthings)}} to the newly placed patchbay.
			
		
  			
	  	{{helpNode(
	  		header:### The New Patchbay dialog|
	  		id:newpbdlg|
	  		contents:
	  			![[PatchNew-Dialog.png|FloatRight]]


	  			{{helpNode(
	  				header:<span class=cmdDialog>Signal</span>|
	  				contents:Select either "Audio" or "Video" signal.
	  			)}}

	  			{{helpNode(
	  				header:<span class=cmdDialog>Type</span>|
	  				contents:
	  					With Audio, select either "Longframe" or "Bantam".
	  					With Video, "Standard" is the only option.
	  			)}}

	  			{{helpNode(
	  				header:<span class=cmdDialog>RU</span>|
	  				contents:Specify the height of the patchbay, in standard rack units.
	  			)}}

	  			{{helpNode(
	  				header:<span class=cmdDialog># of Positions</span>|
	  				contents:Specify the number of patch positions you would like.
	  			)}}

	  			{{helpNode(
	  				header:<span class=cmdDialog>Spacing</span>|
	  				contents:When configuring an Audio patchbay with Bantam connectors,
	  							the spacing of the patch positions can be either "Even",
	  							or "Stereo", where they are grouped in pairs.
	  			)}}

	  			{{helpNode(
	  				header:<span class=cmdDialog>Rear Connection</span>|
	  				contents:Specify what kind of connection is used on the rear of the patchbay.
	  						Video patchbays always have BNC connectors on the rear.
	  			)}}

	  			{{helpNode(
	  				header:<span class=cmdDialog>Start Normals</span>|
	  				contents:Specify how you would like the patchbay to be normalled to start.
	  							This setting can be changed using PatchNormConfig.
	  			)}}

	  			{{helpNode(
	  				header:<span class=cmdDialog>Row 1 Tag</span> & <span class=cmdDialog>Row 2 Tag</span>|
	  				contents:Provide a label for each row.
	  							These labels will be used on the left and right ends of the label strip of the patchbay.
	  							These labels will also be used in the composition of a block name for the patchbay,
	  							and so must generate a unique block name.
	  			)}}

	  			{{helpNode(
	  				header:<span class=cmdDialog>BName</span>|
	  				contents:Provides a preview of the generated block name for the patchbay block.
	  			)}}

	  			{{helpNode(
	  				header:<span class=cmdDialog>Model Number</span>|
	  				contents:Provides an approximate preview of the actual model number for the patchbay as defined.
	  			)}}

	  			{{helpNode(
	  				header:<span class=cmdDialogButton>OK</span>|
	  				contents:Accept the settings, and proceed to place the patchbay block in modelspace.
	  			)}}

	  			{{helpNode(
	  				header:<span class=cmdDialogButton>Cancel</span>|
	  				contents:Discard settings, and exit the command without making a patchbay.
	  			)}}
	  					
	  	)}}

	  	{{helpNode(
	  		header:### Place the patchbay|
	  		id:pbplace|
	  		contents:
	  			![[PatchNew-Results.png|FloatRight]]
	  			Upon accepting the settings in the {{headerLink(text:New Patchbay dialog|id:newpbdlg)}},
	  			you will be asked to place the patchbay into modelspace.
	  			Select a location for the bottom-left corner of the block, and it will be created.
	  			Once the block has been placed,
	  			the commands PatchNormConfig and PatchLabConfig will be run on the new patchbay.
	  	)}}

)}}

{{helpNode(
	header:### Things you probably want to do to the patchbay|
	id:otherthings|
	contents:
		
			
				- PatchNormConfig - {{cmdDesc(cmdName:PatchNormConfig)}}
				- PatchLabConfig - {{cmdDesc(cmdName:PatchLabConfig)}}
				- PatchClone - {{cmdDesc(cmdName:PatchClone)}}
				- PatchRename - {{cmdDesc(cmdName:PatchRename)}}
				- PatchLabel - {{cmdDesc(cmdName:PatchLabel)}}
				- PatchClear - {{cmdDesc(cmdName:PatchClear)}}
				- PatchExtractStrips - {{cmdDesc(cmdName:PatchExtractStrips)}}
			
		
)}}


---

# PatchNormals Command


# PatchNormals
Edit the normals on a patchbay




---

# PatchNormConfig Command


# PatchNormConfig
Configure the normals in a patchbay block



{{helpNode(
	header:## Use|
	contents:It may be necessary to alter the normal setup for a patchbay.
			PatchNormConfig allows you to change the normal setting for each position on the patchbay,
			and have the block update to display the new settings.
			
)}}

{{helpNode(
	header:## Procedure|
	contents:
		
			
				- Select a patchbay block created using PatchNew.
				- Define the normal settings in the normals dialog.
			
		

		{{helpNode(
			header:### The normals dialog|
			id:normconfigdlg|
			contents:
				![[PatchNormConfig-Dialog.png|FloatRight]]

				{{helpNode(
					header:<span class=cmdDialog>None</span> / <span class=cmdDialog>Half</span> / <span class=cmdDialog>Full</span>|
					contents:
						Select the normal setting for each position in the patchbay.
						Select from the following:
		  				<dl>
		  					<dt>None</dt>
		  					<dd>No connection between the top and bottom connector.</dd>

		  					<dt>Half-Normal</dt>
		  					<dd>The top and bottom connectors are connected,
		  					unless a patch cable is plugged into the bottom connector.</dd>

		  					<dt>Full-Normal</dt>
		  					<dd>The top and bottom connectors are connected,
		  					regardless of patch cables plugged into either connector.</dd>
		  				</dl>
		  		)}}

		  		{{helpNode(
		  			header:<span class=cmdDialog>Cascade</span>|
		  			contents:If this is checked, setting a normal will cause the same normal setting to be set in the next position,
		  			all the way down the row.
		  			If you previously set one of the normals later in the row, the cascade will only flow until it hits that position.
		  			Cascade is the easiest way of changing a large number of normals at once.
		  		)}}

		  		{{helpNode(
		  			header:<span class=cmdDialogButton>OK</span>|
		  			contents:Accept the new normal settings, apply them to the patchbay block, and update its visuals.
		  		)}}

		  		{{helpNode(
		  			header:<span class=cmdDialogButton>Cancel</span>|
		  			contents:Discard any changes to the normal settings, exit the command.
		  		)}}
		)}}

		![[PatchNormConfig-Results.png|FloatRight]]
		Upon accepting the normal settings, the block will be updated to reflect the new settings.
)}}


{{helpNode(
	header:### Things you probably want to do to the patchbay|
	id:otherthings|
	contents:
		
			
				- PatchNew - {{cmdDesc(cmdName:PatchNew)}}
				- PatchLabConfig - {{cmdDesc(cmdName:PatchLabConfig)}}
				- PatchClone - {{cmdDesc(cmdName:PatchClone)}}
				- PatchRename - {{cmdDesc(cmdName:PatchRename)}}
				- PatchLabel - {{cmdDesc(cmdName:PatchLabel)}}
				- PatchClear - {{cmdDesc(cmdName:PatchClear)}}
				- PatchExtractStrips - {{cmdDesc(cmdName:PatchExtractStrips)}}
			
		
)}}


---

# PatchPointAssign Command


# PatchPointAssign
Assign specific patch row and number to a loose patchpoint




---

# PatchRename Command


# PatchRename
Rename a patchbay block



{{helpNode(
	header:## Use|
	contents:
		Patchbays are created as blocks.
		The name of each patchbay block can be changed using the built-in AutoCAD command rename,
		however, because of the way the blocks are created and managed, its not a good idea to use that command.
		PatchRename allows you to rename a patchbay.
)}}

{{helpNode(
	header:## Procedure|
	contents:
		
			
				- {{headerLink(text:Select the panel to rename|id:patchrenameselect)}}
				- {{headerLink(text:Provide a new name|id:patchrenamenewname)}}
			
		
		
		{{helpNode(
			header:<span class=cmdPrompt>Select the panel to rename:</span>|
			id:patchrenameselect|
			contents:Select a patchbay created with PatchNew.
		)}}

		{{helpNode(
			header:### Provide a new name|
			id:patchrenamenewname|
			contents:
				![[PatchRename-Dialog.png|FloatRight]]
				You will be presented with the Patchbay Renamer dialog.

				{{helpNode(
					header:<span class=cmdDialog>Old Name</span>|
					contents:Displays the name of the selected patchbay block.
				)}}

				{{helpNode(
					header:<span class=cmdDialog>Row 1 Tag</span> & <span class=cmdDialog>Row 2 Tag</span>|
					contents:
						Provide new tags	to compose a new block name.
						The new block name must be a unique block name in the current drawing.
				)}}
				
				{{helpNode(
					header:<span class=cmdDialog>New Name</span>|
					contents:Displays the newly composed block name.
				)}}

				{{helpNode(
					header:<span class=cmdDialogButton>OK</span>|
					contents:Accept the new name, rename the selected patchbay.
				)}}

				{{helpNode(
					header:<span class=cmdDialogButton>Cancel</span>|
					contents:Cancel the command, don't rename the patchbay.
				)}}
						
		)}}
)}}


{{helpNode(
	header:### Things you probably want to do to the patchbay|
	id:otherthings|
	contents:
		
			
				- PatchNew - {{cmdDesc(cmdName:PatchNew)}}
				- PatchNormConfig - {{cmdDesc(cmdName:PatchNormConfig)}}
				- PatchLabConfig - {{cmdDesc(cmdName:PatchLabConfig)}}
				- PatchClone - {{cmdDesc(cmdName:PatchClone)}}
				- PatchLabel - {{cmdDesc(cmdName:PatchLabel)}}
				- PatchClear - {{cmdDesc(cmdName:PatchClear)}}
				- PatchExtractStrips - {{cmdDesc(cmdName:PatchExtractStrips)}}
			
		
)}}


---

# PCLabel Command


# PCLabel
Create connector-level labels on the panel



{{note(text:All panel commands must be run from a drawing started from the "AVG PANEL MAKER.dwt" file.)}}


## Procedure

	
		- Select the connector(s) on a panel to be labelled (or to edit or delete the label)
		- Choose the labelling mode, and settings
		- Provide the label text
	


## Select the connector(s) on a panel to be labelled

	<dl>
		<dt><span class=cmdPrompt>Select the starting connector (or some text to edit or delete) or <End>:</span></dt>
		<dd>Select a connector, or the associated cutout, inside of a panel block.
		If you type "E", or press <span class=keyboardKey>Enter</span>, you will end selection.</dd>

		<dt><span class=cmdPrompt>Select the ending connector or [Individual]<Individual>:</span></dt>
		<dd>Select the end connector.  You are selecting the connector at the other end of the series or group that you are labelling.
		You can select the same connector if you want to label just one, or press <span class=keyboardKey>Enter</span>
		</dd>
	</dl>


## Use the selection phase to edit or delete labels

	<dl>
		<dt><span class=cmdPrompt>Select the starting connector (or some text to edit or delete) or <End>:</span></dt>
		<dd>If you would like to edit or delete an existing connector label, select it, or it's bar, at this point in time.</dd>

		<dt><span class=cmdPrompt>Edit or Delete [Edit/Delete] <Edit>:</span></dt>
		<dd>Select either Edit or Delete.  Pressing <span class=keyboardKey>Enter</span> will select Edit.</dd>
		<dd>If you select Delete, the chosen label and any associated bars will be deleted.</dd>
		<dd>If you select Edit, the chosen label will be available for editing in a text editor dialog.
		Once the changes have been made, the label will be recreated in the panel, and bars will be added, if necessary.</dd>
	</dl>



## Choose the labelling mode, and settings
![[PCLabel-Dialog.png|FloatRight]]

	<dl>
		<dt><span class=cmdDialog>Mode</span></dt>
		<dd>There are 3 main ways of labelling connectors in a panel:
			<dl>
				<dt><span class=cmdDialog>Individual</span></dt>
				<dd>An individual label is a single label above a single connector.
				If you chose only one connector during connector selection, no other mode will be available in this dialog.
				Individual labels cannot be created with bars, but can be created with a box.
				</dd>

				<dt><span class=cmdDialog>Series</span></dt>
				<dd>Series labelling is used when a number of connectors should be labelled with a common base,
				but some incrementing portion as well.
				Series labels cannot be created with either bar or box.</dd>

				<dt><span class=cmdDialog>Group</span></dt>
				<dd>Group labelling is used when a number of connectors are all being labelled with a single note.
				Group labels may use bars or boxes.
				</dd>
			</dl>
		</dd>


		<dt><span class=cmdDialog>Row</span></dt>
		<dd>Specify the label row in which you would like to place a new label.
		The rows are arranged above the connectors as laid out on the dialog, row 1 is closest to the connectors.
		</dd>

		<dt><span class=cmdDialog>Bar</span></dt>
		<dd>![[PCLabel-Results-GroupBar.png|FloatRight]]
		Bars are spanning lines next to labels to show that this label applies to multiple connectors.
		Bars are available in Group mode only.</dd>

		
		<dt><span class=cmdDialog>Box</span></dt>
		<dd>![[PCLabel-Results-GroupBox.png|FloatRight]]
		Boxes are like Bars, but they completely enclose the connector(s) on the sides and bottom as well.
		Boxes are available in Individual, and Group modes only.</dd>

		<dt><span class=cmdDialog>OK</span></dt>
		<dd>Accept the settings, and proceed to provide the label text.</dd>

		<dt><span class=cmdDialog>Cancel</span></dt>
		<dd>Exit the dialog, don't label the selected connectors.</dd>
	</dl>



## Series Labelling Options
![[PCLabel-Dialog-Series-Config.png|FloatRight]]
Only if you are in Series mode, you will now be presented with the Series Label dialog:
	<dl>
		<dt><span class=cmdDialog>Label Prefix:</span></dt>
		<dd>Provide a common string which will be used at the beginning of each label.</dd>

		<dt><span class=cmdDialog>Starting #:</span></dt>
		<dd>Provide a starting number.  This number will be incremented by 1 for each label created.</dd>

		<dt><span class=cmdDialog>Label Suffix:</span></dt>
		<dd>Provide a common string which will be used at the end of each label.</dd>

		<dt><span class=cmdDialog>Add Spaces</span></dt>
		<dd>Check this box to add spaces between the prefix, number, and suffix.</dd>

		<dt><span class=cmdDialog>OK</span></dt>
		<dd>Accept the settings, label the connectors.</dd>

		<dt><span class=cmdDialog>Cancel</span></dt>
		<dd>Exit the dialog, don't label the selected connectors.</dd>
	</dl>



## Provide the label text
If you are in Individual or Group mode, you will now be presented with the text editor dialog above the selected connector(s).
Provide the label.  Once you accept the changes made to the text, it will be pushed into the panel block,
and bars or box will be created as necessary.

![[PCLabel-Results.png|Full]]



## Things you probably want to do with the panel

	- Configure the connectors on the panel
	- Add custom connectors to the panel (custom box panels only)
	- Rotate the panel (custom box panels only)
	- Move connectors on the panel (custom box panels only)
	- Rotate connectors on the panel (custom box panels only)
	- Delete connectors from the panel (custom box panels only)
	- Clone the panel to create a duplicate
	- Rename the panel
	- Label the panel
	- Create links between connectors
	- Delete all engraving from the panel
	- Prep the panel for engraving


---

# PClear Command


# PClear
Clear all engraving objects from a panel block



{{note(text:All panel commands must be run from a drawing started from the "AVG PANEL MAKER.dwt" file.)}}
Immediately deletes all engraving from the selected panel.


## Things you probably want to do with the panel

	- Configure the connectors on the panel
	- Rotate the panel (custom box panels only)
	- Add custom connectors to the panel (custom box panels only)
	- Move connectors on the panel (custom box panels only)
	- Rotate connectors on the panel (custom box panels only)
	- Delete connectors from the panel (custom box panels only)
	- Clone the panel to create a duplicate
	- Rename the panel
	- Label the panel
	- Label connectors on the panel
	- Create links between connectors
	- Prep the panel for engraving


---

# PClone Command


# PClone
Create a copy of a panel block, with a new name



{{note(text:All panel commands must be run from a drawing started from the "AVG PANEL MAKER.dwt" file.)}}

Panels are created as blocks.
If you copy a panel block, and attempt to label the panel,
any changes you make to the new panel will affect the old panel as well.  That's how blocks work.
In order to copy the panel and create a new panel, you would have to copy the block definition and save it as a new block.
PClone allows you to very quickly create a clone of a panel.

## Procedure
![[PClone-Dialog.png|FloatRight]]

	
		- 
			<dl>
				<dt><span class=cmdPrompt>Select the panel to clone:</span></dt>
				<dd>Select an existing panel block that you would like to clone.</dd>
			</dl>
		

		- 
			<dl>
				<dt><span class=cmdDialog>Supply a new name for the panel:</span></dt>
				<dd>Specify a new name.  This must be a unique name among blocks in the current drawing.</dd>
			</dl>
		

		- Place the new panel block in the drawing.
	
	
The newly created panel block will be identical to the first in type, connector configuration, labelling, etc.




## Things you probably want to do with the panel

	- Configure the connectors on the panel
	- Rotate the panel (custom box panels only)
	- Add custom connectors to the panel (custom box panels only)
	- Move connectors on the panel (custom box panels only)
	- Rotate connectors on the panel (custom box panels only)
	- Delete connectors from the panel (custom box panels only)
	- Rename the panel
	- Label the panel
	- Label connectors on the panel
	- Create links between connectors
	- Delete all engraving from the panel
	- Prep the panel for engraving


---

# PConfig Command


# PConfig
Allow a user to completely configure a panel



{{note(text:All panel commands must be run from a drawing started from the "AVG PANEL MAKER.dwt" file.)}}
Panels are just hunks of metal until they have connectors.
PConfig allows you to specify a connector for each slot on the panel.

## Procedure

	
		- Select the panel to be configured
		- If this is a box panel, and there are custom connectors,
		you must now specify what class of connectors you want to configure
		- Specify what connector you would like, in the PConfig dialog
	


## Select class of connectors
![[PConfig-Dialog-BasicOrCustom.png|FloatRight]]
Due to the way in which connectors and custom connectors are managed,
it would have been very difficult to include both types on a single dialog.
If the selected panel contains any custom connectors, you will need to tell the tool which class of connectors you want to configure.
Click the <span class=cmdDialogButton>Basic</span> button to configure the basic connectors,
click the <span class=cmdDialogButton>Custom</span> button to configure the custom connectors.



## The PConfig dialog
![[PConfig-Dialog.png|FloatRight]]

	<dl>
		<dt>Connector drop-down</dt>
		<dd>Each connector slot will be represented by a drop-down list.
		Use each slot's drop-down to select the desired connector for that slot.
		The selection will be filtered to only show the connectors which are compatible with the slot's hole.
		</dd>

		<dt><span class=cmdDialog>Cascade</span></dt>
		<dd>If this is checked, setting a connector will cause the same connector to be set in the next slot, all the way down the panel.
		If you previously set one of the connectors later in the panel, the cascade will only flow until it hits that connector.
		Cascade is the easiest way of changing all connectors in the panel at once.
		</dd>

		<dt><span class=cmdDialogButton>New Connector</span></dt>
		<dd>Clicking this button will launch the New Connector dialog.
		A new connector type provided there will show up in the drop-downs, and can be applied to any slot it is compatible with.
		When created in the block, the new connector will only display as text.
		New connector blocks must be added manually to the template file.
		</dd>

		<dt><span class=cmdDialogButton>OK</span></dt>
		<dd>Accept the current configuration, and apply it to the previously selected panel.</dd>

		<dt><span class=cmdDialogButton>Cancel</span></dt>
		<dd>Discard any changes made, don't apply the configuration to the previously selected panel.</dd>
	</dl>



## New Connector dialog
![[PConfig-Dialog-NewConnector.png|FloatRight]]

	<dl>
		<dt><span class=cmdDialog>Conn. Style</span></dt>
		<dd>Select the connector style in this drop-down.
		The new connector will be added to this style's list, and will be available on all connector slots which are of the same style.
		</dd>

		<dt><span class=cmdDialog>Connector:</span></dt>
		<dd>Provide the name of the new connector in this field.
		It's probably a good idea to keep this short, likely under 8 characters, as any longer and it's probably going to exceed the confines of the connector.
		</dd>

		<dt><span class=cmdDialogButton>OK</span></dt>
		<dd>Accept the new connector settings, add the new connector to the connector style list, and have it available in PConfig later.</dd>

		<dt><span class=cmdDialogButton>Cancel</span></dt>
		<dd>Exit the new connector dialog without adding a new connector.</dd>
	</dl>



## Results
![[PConfig-Results.png|FloatRight]]
Upon accepting the new panel configuration, the existing panel block will be updated to reflect the changes.


## Things you probably want to do with the panel

	- Rotate the panel (custom box panels only)
	- Add custom connectors to the panel (custom box panels only)
	- Move connectors on the panel (custom box panels only)
	- Rotate connectors on the panel (custom box panels only)
	- Delete connectors from the panel (custom box panels only)
	- Clone the panel to create a duplicate
	- Rename the panel
	- Label the panel
	- Label connectors on the panel
	- Create links between connectors
	- Delete all engraving from the panel
	- Prep the panel for engraving


---

# PConnDelete Command


# PConnDelete
Allow the user to delete connector cutouts, the associated connector, and any associated links or labels and bars



{{note(text:All panel commands must be run from a drawing started from the "AVG PANEL MAKER.dwt" file.)}}


Connectors on box panels can be deleted.

## Procedure

	<dl>
		<dt><span class=cmdPrompt>Select the connector to delete:</span></dt>
		<dd>Select a connector or it's hole on a box style panel.
		The connector, its cutout, and any associated links labels and bars will be deleted from the panel.</dd>
		<dd>Continue deleting connectors until you press <span class=keyboardKey>Enter</span>.</dd>
	</dl>



## Things you probably want to do with the panel

	- Configure the connectors on the panel
	- Rotate the panel (custom box panels only)
	- Add custom connectors to the panel (custom box panels only)
	- Move connectors on the panel (custom box panels only)
	- Rotate connectors on the panel (custom box panels only)
	- Clone the panel to create a duplicate
	- Rename the panel
	- Label the panel
	- Label connectors on the panel
	- Create links between connectors
	- Delete all engraving from the panel
	- Prep the panel for engraving


---

# PConnMove Command


# PConnMove
Move a custom connector within a box panel



{{note(text:All panel commands must be run from a drawing started from the "AVG PANEL MAKER.dwt" file.)}}


Connectors on box style panels can be moved.
## Procedure

	<dl>
		<dt><span class=cmdPrompt>Select the connector to move:</span></dt>
		<dd>Select a connector (on a box panel) to be moved.</dd>

		<dt><span class=cmdPrompt>Specify where to move the connector to:</span></dt>
		<dd>Specify a new location for the connector.
		This point represents the new insertion point for the connector and cutout blocks.
		This will almost always be the center of the hole.
		</dd>

		

		Continue moving connectors until you press <span class=keyboardKey>Enter</span> or <span class=keyboardKey>Escape</span>.
	</dl>



## Things you probably want to do with the panel

	- Configure the connectors on the panel
	- Rotate the panel (custom box panels only)
	- Add custom connectors to the panel (custom box panels only)
	- Rotate connectors on the panel (custom box panels only)
	- Delete connectors from the panel (custom box panels only)
	- Clone the panel to create a duplicate
	- Rename the panel
	- Label the panel
	- Label connectors on the panel
	- Create links between connectors
	- Delete all engraving from the panel
	- Prep the panel for engraving


---

# PConnRotate Command


# PConnRotate
Allow the user to rotate connector cutouts, and the associated connector



{{note(text:All panel commands must be run from a drawing started from the "AVG PANEL MAKER.dwt" file.)}}


Connectors on box style panels can be rotated.
## Procedure

	<dl>
		<dt><span class=cmdPrompt>Select the connector to rotate:</span></dt>
		<dd>Select a connector on a box panel to be rotated.
		The selected connector and cutout will be rotated 90 degrees in the clockwise direction.</dd>
		<dd>Continue rotating connectors until you press <span class=keyboardKey>Enter</span>.</dd>
	</dl>



## Things you probably want to do with the panel

	- Configure the connectors on the panel
	- Rotate the panel (custom box panels only)
	- Add custom connectors to the panel (custom box panels only)
	- Move connectors on the panel (custom box panels only)
	- Delete connectors from the panel (custom box panels only)
	- Clone the panel to create a duplicate
	- Rename the panel
	- Label the panel
	- Label connectors on the panel
	- Create links between connectors
	- Delete all engraving from the panel
	- Prep the panel for engraving


---

# PDFDirect Command


# PDFDirect
Open this drawing's PDF folder in windows explorer



{{helpNode(
	header:## Use|
	contents:
		It can be super helpful to have the current drawing's PDF folder open in windows explorer.
)}}


{{helpNode(
	header:## Procedure|
	contents:
		Assuming that, in the current drawing's folder, there is another folder named "PDF",
		opens that folder in windows explorer.
		See also, Direct
)}}


---

# People2D Command


# People2D
Open the design centre to the 2D people blocks



![[People2d-DesignCenter.png|FloatRight]]
Opens the design center window,
pointing to the blocks collections of the 2D people source file.
This interface can be used to select and insert 2D people blocks into your drawing.
Simply double-click on the person you want to insert, or drag them into your drawing,
and a block insertion routine will be triggered.
The inserted block will be placed on the current layer.


---

# People3D Command


# People3D
Open the design centre to the 3d people blocks



![[People3d-DesignCenter.png|FloatRight]]
Opens the design center window,
pointing to the blocks collections of the 3D people source file.
This interface can be used to select and insert 3D people blocks into your drawing.
Simply double-click on the person you want to insert, or drag them into your drawing,
and a block insertion routine will be triggered.
The inserted block will be placed on the current layer.


---

# PFixBadBNames Command


# PFixBadBNames
`= this.blurb `



More documentation of the PFixBadBNames Command


---

# PhantomPatchPanel Command


# PhantomPatchPanel
`= this.blurb `



More documentation of the PhantomPatchPanel Command


---

# PhoneList Command


# PhoneList
Display the phonelist for the user



![[Phonelist.png|FloatRight]]
Displays a dialog which allows you to find other Aligned Vision Group employees' contact information.


---

# PiFun Command


# PiFun
Have some \"fun\" with Pi, search it for numbers, etc.



#todo Delete this command
#todo Delete this file


---

# PlaceMicArray Command


# PlaceMicArray
`= this.blurb `



More documentation of the PlaceMicArray Command


---

# PlanRacks Command


# PlanRacks
`= this.blurb `



More documentation of the PlanRacks Command


---

# PLaser Command


# PLaser
Prepare a panel block for laser engraving



{{note(text:All panel commands must be run from a drawing started from the "AVG PANEL MAKER.dwt" file.)}}

![[PLaser-Before.png|Full]]
Upon running PLaser,
you will be presented with the following prompt:
<span class=cmdPrompt>Select objects:</span>
Select a panel.


The selected panel will be instantly copied to the right 30 units.
The copied panel will be exploded and the ex-contents of the panel will be sorted out and placed on proper layers for laser engraving.

![[PLaser-After.png|Full]]


## Things you probably want to do with the panel

	- Configure the connectors on the panel
	- Rotate the panel (custom box panels only)
	- Add custom connectors to the panel (custom box panels only)
	- Move connectors on the panel (custom box panels only)
	- Rotate connectors on the panel (custom box panels only)
	- Delete connectors from the panel (custom box panels only)
	- Clone the panel to create a duplicate
	- Rename the panel
	- Label the panel
	- Label connectors on the panel
	- Create links between connectors
	- Delete all engraving from the panel


---

# PLink Command


# PLink
Create panel links, using the clicking device



{{note(text:All panel commands must be run from a drawing started from the "AVG PANEL MAKER.dwt" file.)}}

## Procedure
![[PLink-Results.png|FloatRight]]

	
		- 
			<dl>
				<dt><span class=cmdPrompt>Select the first connector to link (or a link to delete):</span></dt>
				<dd>Select a connector or cutout.</dd>
				<dd>OR</dd>
				<dd>Select an existing link, and it will be deleted.</dd>
			</dl>
		

		- 
			<dl>
				<dt><span class=cmdPrompt>Select the second connector to link:</span></dt>
				<dd>Select a connector adjacent to the first.
				A link will be immediately created between the two connectors.</dd>
			</dl>
		
	



## Things you probably want to do with the panel

	- Configure the connectors on the panel
	- Rotate the panel (custom box panels only)
	- Add custom connectors to the panel (custom box panels only)
	- Move connectors on the panel (custom box panels only)
	- Rotate connectors on the panel (custom box panels only)
	- Delete connectors from the panel (custom box panels only)
	- Clone the panel to create a duplicate
	- Rename the panel
	- Label the panel
	- Label connectors on the panel
	- Delete all engraving from the panel
	- Prep the panel for engraving


---

# PNew Command


# PNew
Create a new panel, store as a block in the drawing.



{{note(text:All panel commands must be run from a drawing started from the "AVG PANEL MAKER.dwt" file.)}}


![[PNew-Dialog-TypeSelector.png|FloatRight]]
Starts the process of designing the engraving a panel.
Allows you to select one of the following panel types to start building:

	- RU panels for racks
	- Gang panels for 1-5 gang boxes
	- Non-stock, leftover panels in our inventory
	- Custom panels for boxes of a variety of sizes
	- Decora cutouts (this isn't a very good command, something better is coming soon...



## RU panels for racks
![[PNew-Dialog-RU.png|FloatRight]]
Specify a name, and select the panel style you want to use.


## Gang panels for 1-5 gang boxes
![[PNew-Dialog-Gang.png|FloatRight]]
Specify a name, and select the panel style you want to use.


## Non-stock, leftover panels in our inventory
![[PNew-Dialog-NonStock.png|FloatRight]]
Specify a name, and select the panel style you want to use.


## Custom panels for boxes of a variety of sizes
![[PNew-Dialog-Box-Autofill.png|FloatRight]]
![[PNew-Dialog-Box.png|FloatRight]]
Specify a name, and select the panel style you want to use.
With custom box panels, you must also specify whether the box is surface- or flush-mounted.
If you select flush mounted, the created panel will have a 1/2" margin added all around.
Upon accepting the name and panel type, you will be presented with the connector creation method dialog.
With a custom box panel, you have the option of creating a blank panel, to which you can later add connectors,
using AddCustomConnector, or you can auto-fill the panel with D-Holes on a standard spacing.




## Decora cutouts
![[PNew-Dialog-Decora.png|FloatRight]]
Specify a name, and select which D-Hole cutouts you would like, from the following:
	
		- Both
		- Top
		- Bottom
		- None
	
	It seems, on closer inspection, that this tool doesn't allow you to set the rotation of the D-Holes.
	That's lame, and should be fixed.



Upon placing the panel into the drawing, the PConfig command will immediately be triggered.





{{devNote(text:"#" is allowed in block names, but causes problems for the user.
"#" should NOT be in the PanelName field, and should be filtered when the user attempts to use it.)}}


## Things you probably want to do with the panel

	- Configure the connectors on the panel
	- Rotate the panel (custom box panels only)
	- Add custom connectors to the panel (custom box panels only)
	- Move connectors on the panel (custom box panels only)
	- Rotate connectors on the panel (custom box panels only)
	- Delete connectors from the panel (custom box panels only)
	- Clone the panel to create a duplicate
	- Rename the panel
	- Label the panel
	- Label connectors on the panel
	- Create links between connectors
	- Delete all engraving from the panel
	- Prep the panel for engraving


---

# PoeBudgetCalculator Command


# PoEBudgetCalculator
`= this.blurb `



More documentation of the PoeBudgetCalculator Command


---

# Popcorn Command


# Popcorn
Play the classic Hot Butter song, PopCorn






---

# PowerAndHeatLoadCalculator Command



# PowerAndHeatLoadCalculator Command
---
![[PowerAndHeatLoadCalculator.png]]
## Browsing

### Search
The list of available selectable parts is first limited based upon the contents of the search field. Only parts whose combined Manufacturer, Model, and Descriptions contain the search field will be displayed.

### Only Power/heat parts
The list of selectable parts is then limited based upon the setting of this checkbox. If this checkbox is checked, then only parts that contain information for power or heat will be displayed.

### Manufacturer
The list of manufacturers of parts that match the current search field. Selecting a manufacturer will update the list of models

### Model
The list of models that match the current search field. Selecting a model will set it as current, displaying that part's information in the Part Information section

### Edit Part
The PartsManager Command will be displayed for the currently selected part. Saved changes to that part will be reflected upon returning to this dialog

### New Part
The PartsManager Command will be displayed for a new part. The saved new part will be available for use upon returning to this dialog 

### +
Adds the currently selected part to the table on the right. Can also be used to duplicated items in the table, it that's what was selected last

-
Removes the currently selected part from the table on the right.

The listbox beneath the + and - buttons displays a summary of the relevant power and heat information for the currently selected part

### The big table that looks like a spreadsheet
It looks just like that spreadsheet. Watch the numbers change ooo math pretty

The table itself doesn't do much here, except allow selection which can control duplication or removal with the + and - buttons

## CAD Block
We can use this information to create and update a block in a CAD drawing

### New
Create and place a new PowerAndHeatLoadCalculation table block in the current drawing

### Update
Having selected a PowerAndHeatLoadCalculation table block at the start of the command and made some changes in this dialog, update the previously selected table. Note: If you aren't actually changing anything in the table, you may be looking for UpdatePowerTables

### To Excel
Export the PowerAndHeatLoadCalculation table to a new Excel spreadsheet



---

# PowerCommNotesOverride Command


# PowerCommNotesOverride
Create overrides for the power/comm legend



The power and comm devices legend contains notes and footnotes.
The defaults can be changed using PowerCommNotesOverride
{{note(text:Once PowerCommNotesOverride has been run,
the power and comms table will be generated from the overridden notes.)}}


## The Power & Comm Notes Override Dialog
![[PowerCommNotesOverride-Dialog-Start.png|Full]]

	<dl>
		<dt><span class=cmdDialogButton>Edit Notes</span></dt>
		<dd>Edit the currently selected device's notes.
		Opens the Power and Comm Device Notes dialog.</dd>

		<dt><span class=cmdDialog>FootNotes</span></dt>
		<dd>
			<dl>
				<dt><span class=cmdDialogButton>Up</span></dt>
				<dd>Move the currently selected footnote up in the list.</dd>

				<dt><span class=cmdDialogButton>Down</span></dt>
				<dd>Move the currently selected footnote down in the list.</dd>
				
				<dt><span class=cmdDialogButton>Add</span></dt>
				<dd>Adds a new footnote to the power & comm override information.
				Opens the FootNote Editor dialog with empty information.</dd>

				<dt><span class=cmdDialogButton>Edit</span></dt>
				<dd>Edit the currently selected footnote.
				Opens the FootNote Editor dialog with the currently selected footnote's information.</dd>

				<dt><span class=cmdDialogButton>Delete</span></dt>
				<dd>Deletes the currently selected footnote.</dd>
			</dl>
		</dd>

		<dt><span class=cmdDialogButton>OK</span></dt>
		<dd>Upon accepting new overrides, the power and comms table will be updated.
		This is equivalent to running UpdateLegends.</dd>
	</dl>



## The Power and Comm Device Notes Editor
![[PowerCommNotesOverride-Dialog-NotesEditor.png|FloatRight]]

	<dl>
		<dt><span class=cmdDialogButton>Add</span></dt>
		<dd>Add a note to the device's legend listing.</dd>

		<dt><span class=cmdDialogButton>Edit</span></dt>
		<dd>Edit the currently selected legend listing.</dd>

		<dt><span class=cmdDialogButton>Delete</span></dt>
		<dd>Delete the currently selected legend listing.</dd>

		<dt><span class=cmdDialog>Backbox</span></dt>
		<dt><span class=cmdDialog>Cable</span></dt>
		<dt><span class=cmdDialog>Description and/or Notes</span></dt>
		<dd>Provide notes as desired for each of the above, or point to footnotes.</dd>

		<dt><span class=cmdDialogButton>OK</span></dt>
		<dd>Accept the current overrides for the current device.</dd>
	</dl>



## FootNote Editor Dialog
![[PowerCommNotesOverride-Dialog-FootNoteEditor.png|Full]]

	<dl>
		<dt><span class=cmdDialog>Number:</span></dt>
		<dd>Provide a footnote number.</dd>

		<dt><span class=cmdDialog>Note:</span></dt>
		<dd>Provide a note.</dd>
	</dl>




---

# PPLabel Command


# PPLabel
Create Panel-level labels on the panel



{{note(text:All panel commands must be run from a drawing started from the "AVG PANEL MAKER.dwt" file.)}}
In addition to connector labels, it can be beneficial to label the panel itself.
This label is usually the name or id of the panel.
PPLabel simplifies the process of labelling the panel.


## The initial PPLabel dialog
![[PPLabel-Dialog-Start.png|FloatRight]]

	<dl>
		<dt><span class=cmdDialogButton>Corner</span></dt>
		<dd>Create a label in the corner of a panel.
		Launches the corner labelling dialog</dd>

		<dt><span class=cmdDialogButton>Free</span></dt>
		<dd>Create a label in an arbitrary location on the panel.</dd>
		
		<dt><span class=cmdDialogButton>Delete</span></dt>
		<dd>Allows you to select and delete any panel labels.</dd>

		<dt><span class=cmdDialogButton>Cancel</span></dt>
		<dd>Exit the PPLabel command, don't do anything to any panel labels.</dd>
	</dl>



## The corner label dialog
![[PPLabel-Dialog-Corner.png|FloatRight]]

	<dl>
		<dt><span class=cmdDialog>Select corner(s)</span></dt>
		<dd>Select one or more corners to label.
		Each selected corner will be labelled with the same string.</dd>

		<dt><span class=cmdDialog>Use panel name</span></dt>
		<dd>If this is checked, the label will initially be created with the entire contents of the panel name.
		You are able to change the contents of the label before accepting it.</dd>
	</dl>



## The text justification dialog
![[PPLabel-Dialog-Free-Justification.png|FloatRight]]
When using the Free label mode, upon selecting a point, you must specify the text justification.


## Results
![[PPLabel-Results-Corner.png|FloatRight]]
Upon accepting the contents of the text, the label will be created and pushed into the panel block.


## Things you probably want to do with the panel

	- Configure the connectors on the panel
	- Rotate the panel (custom box panels only)
	- Add custom connectors to the panel (custom box panels only)
	- Move connectors on the panel (custom box panels only)
	- Rotate connectors on the panel (custom box panels only)
	- Delete connectors from the panel (custom box panels only)
	- Clone the panel to create a duplicate
	- Rename the panel
	- Label connectors on the panel
	- Create links between connectors
	- Delete all engraving from the panel
	- Prep the panel for engraving


---

# PRename Command


# PRename
Rename a panel



{{note(text:All panel commands must be run from a drawing started from the "AVG PANEL MAKER.dwt" file.)}}
Every panel has a name, which also happens to be the name of the block it is stored as.
The name can be changed using the built-in AutoCAD command rename, however,
because of the way the blocks are created and managed, that would miss replacing the name in an attribute within the block.
PRename allows you to rename a panel.



## The PRename dialog
![[PRename-Dialog.png|FloatRight]]

	<dl>
		<dt><span class=cmdDialog>Old Panel Name</span></dt>
		<dd>Provide the name of a panel block to be renamed.</dd>

		<dt><span class=cmdDialogButton>Select panel block</span></dt>
		<dd>Allows you to select a panel block in your drawing, and it's name will be placed into the <span class=cmdDialog>Old Panel Name</span> text field.</dd>

		<dt><span class=cmdDialog>New Panel Name</span></dt>
		<dd>Provide a new name for the panel block.
		This name must be unique among all blocks in the current drawing.</dd>

		<dt><span class=cmdDialogButton>OK</span></dt>
		<dd>Accept the current settings and rename the panel</dd>

		<dt><span class=cmdDialogButton>Cancel</span></dt>
		<dd>Exit from the PRename command, don't rename any panels.</dd>
	</dl>



## Things you probably want to do with the panel

	- Configure the connectors on the panel
	- Rotate the panel (custom box panels only)
	- Add custom connectors to the panel (custom box panels only)
	- Move connectors on the panel (custom box panels only)
	- Rotate connectors on the panel (custom box panels only)
	- Delete connectors from the panel (custom box panels only)
	- Clone the panel to create a duplicate
	- Label the panel
	- Label connectors on the panel
	- Create links between connectors
	- Delete all engraving from the panel
	- Prep the panel for engraving


---

# PrepPanelForDXF Command


# PrepPanelForDXF
`= this.blurb `



More documentation of the PrepPanelForDXF Command


---

# PreventativeMaintenanceReport Command


# PreventativeMaintenanceReport
`= this.blurb `



More documentation of the PreventativeMaintenanceReport Command


---

# PreviousLaserItem Command


# PreviousLaserItem
`= this.blurb `



More documentation of the PreviousLaserItem Command


---

# PreviousPlot Command


# PreviousPlot
Repeat the preview plot

---
## Use
Assuming you've previously plotted a single layout, or a view from within ModelSpace,
Plots again with the exact same plot settings.
Equivalent to running the `plot` command, and selecting "\<\<Previous Plot\>\>",
but that could take upwards of 5 seconds.

Useful for plotting individual layouts directly to a printer or plotter, repeatedly.


---
## Related Commands
```dataview
TABLE WITHOUT ID
	link(file.link, commandName) AS " ", blurb as ""
FROM "AutoCAD Command Reference"
WHERE contains(categories, this.categories[0]) AND commandName != this.commandName
```



---

# PreviousPlotOverride Command


# PreviousPlotOverride
`= this.blurb `



More documentation of the PreviousPlotOverride Command


---

# ProjScreenEdit Command


# ProjScreenEdit
Edit a projection screen block



{{helpNode(
	header:## Use|
	contents:Allows you to edit the properties for a projection screen created with ProjScreenMake.
)}}


{{helpNode(
	header:## Procedure|
	contents:
		
			
				- {{headerLink(text:Select a projection screen block|id:projscreeneditselect)}}
				- {{headerLink(text:Edit the projection screen properties in dialog|id:projscreeneditdlg)}}
			
		

		{{helpNode(
			header:### Select a projection screen block|
			id:projscreeneditselect|
			contents:
				{{helpNode(
					header:<span class=cmdPrompt>Select the projection screen to edit:</span>|
					contents:Select a projection screen block created with ProjScreenMake.
				)}}
		)}}

  		{{helpNode(
  			header:### The Projection Screen Builder dialog|
  			id:projscreeneditdlg|
  			contents:
  				![[ProjScreenMake-Dialog.png|FloatRight]]

  				{{helpNode(
  					header:<span class=cmdDialog>Case</span>|
  					contents:
  						Define the physical properties of the projection screen case.

  						{{helpNode(
  							header:<span class=cmdDialog>Width</span>|
  							contents:Provide the width of the projection screen case.
  						)}}
  						
  						{{helpNode(
  							header:<span class=cmdDialog>Height</span>|
  							contents:Provide the height of the projection screen case.
  						)}}
  						{{helpNode(
  							header:<span class=cmdDialog>Depth</span>|
  							contents:Provide the depth of the projection screen case.
  						)}}
  				)}}

  				{{helpNode(
  					header:<span class=cmdDialog>Screen</span>|
  					contents:
  						Define the physical properties of the projection screen.

  						{{helpNode(
  							header:<span class=cmdDialog>Offset from Case Center</span>|
  							contents:
  								Define the placement of the center of the screen relative to the center of the case.

  								{{helpNode(
  									header:<span class=cmdDialog>Left-Right (Left = +)</span>|
  									contents:Provide the left-right center offset.
  												A positive number represents the screen center being left of the case center.
  								)}}

  								{{helpNode(
  									header:<span class=cmdDialog>Front-Back (Front = +)</span>|
  									contents:Provide the front-back center offset.
  												A positive number represents the screen center being in from of the case center.
  								)}}
  						)}}

  						{{helpNode(
  							header:<span class=cmdDialog>Visible Surface</span>|
  							contents:
  								Define the size of the visible surface of the projection screen.

  								{{helpNode(
  									header:<span class=cmdDialog>Visible Width</span>|
  									contents:Provide the width of the screen's visible surface.
  								)}}

  								{{helpNode(
  									header:<span class=cmdDialog>Visible Height</span>|
  									contents:Provide the height of the screen's visible surface.
  								)}}
  						)}}

  						{{helpNode(
  							header:<span class=cmdDialog>Borders</span>|
  							contents:
  								Define the size of the borders around the visible surface.

  								{{helpNode(
  									header:<span class=cmdDialog>Top Border</span>|
  									contents:Provide the width of the border above the visible surface.
  								)}}
  								
  								{{helpNode(
  									header:<span class=cmdDialog>Bottom Border</span>|
  									contents:Provide the width of the border below the visible surface.
  								)}}

  								{{helpNode(
  									header:<span class=cmdDialog>Side Border</span>|
  									contents:Provide the width of the border to the left and right of the visible surface.
  								)}}

  						)}}

  						{{helpNode(
  							header:<span class=cmdDialog>Bar</span>|
  							contents:
  								Define the size of the bar.

  								{{helpNode(
  									header:<span class=cmdDialog>Bar Width</span>|
  									contents:Provide the width of the bar.
  								)}}

  								{{helpNode(
  									header:<span class=cmdDialog>Bar Height</span>|
  									contents:Provide the height of the bar.
  								)}}
  						)}}
  				)}}


  				{{helpNode(
  					header:<span class=cmdDialogButton>OK</span>|
  					contents:Accept the current settings, and build a projection screen.
  				)}}

  				{{helpNode(
  					header:<span class=cmdDialogButton>Cancel</span>|
  					contents:Discard any changes, exit the command, don't create or edit any projection screens.
  				)}}
  		)}}
  )}}


---

# ProjScreenMake Command


# ProjScreenMake
Make a projection screen detail



{{helpNode(
	header:## Use|
	contents:
		The purpose of this command seems to be to create a drawing of a projection screen,
		in front elevation and section.  It currently only draws the front elevation.
		
		
		One possible use for this command would be to complement the command PTDCalc with the ability to draw a projection screen.
)}}


{{helpNode(
	header:## Procedure|
	contents:
		
			
				- {{headerLink(text:Set the projection screen properties in dialog|id:projscreenmakedlg)}}
				- {{headerLink(text:Place the screen|id:projscreenmakeplace)}}
			
		
		

  		{{helpNode(
  			header:### The Projection Screen Builder dialog|
  			id:projscreenmakedlg|
  			contents:
  				![[ProjScreenMake-Dialog.png|FloatRight]]

  				{{helpNode(
  					header:<span class=cmdDialog>Case</span>|
  					contents:
  						Define the physical properties of the projection screen case.

  						{{helpNode(
  							header:<span class=cmdDialog>Width</span>|
  							contents:Provide the width of the projection screen case.
  						)}}
  						
  						{{helpNode(
  							header:<span class=cmdDialog>Height</span>|
  							contents:Provide the height of the projection screen case.
  						)}}
  						{{helpNode(
  							header:<span class=cmdDialog>Depth</span>|
  							contents:Provide the depth of the projection screen case.
  						)}}
  				)}}

  				{{helpNode(
  					header:<span class=cmdDialog>Screen</span>|
  					contents:
  						Define the physical properties of the projection screen.

  						{{helpNode(
  							header:<span class=cmdDialog>Offset from Case Center</span>|
  							contents:
  								Define the placement of the center of the screen relative to the center of the case.

  								{{helpNode(
  									header:<span class=cmdDialog>Left-Right (Left = +)</span>|
  									contents:Provide the left-right center offset.
  												A positive number represents the screen center being left of the case center.
  								)}}

  								{{helpNode(
  									header:<span class=cmdDialog>Front-Back (Front = +)</span>|
  									contents:Provide the front-back center offset.
  												A positive number represents the screen center being in from of the case center.
  								)}}
  						)}}

  						{{helpNode(
  							header:<span class=cmdDialog>Visible Surface</span>|
  							contents:
  								Define the size of the visible surface of the projection screen.

  								{{helpNode(
  									header:<span class=cmdDialog>Visible Width</span>|
  									contents:Provide the width of the screen's visible surface.
  								)}}

  								{{helpNode(
  									header:<span class=cmdDialog>Visible Height</span>|
  									contents:Provide the height of the screen's visible surface.
  								)}}
  						)}}

  						{{helpNode(
  							header:<span class=cmdDialog>Borders</span>|
  							contents:
  								Define the size of the borders around the visible surface.

  								{{helpNode(
  									header:<span class=cmdDialog>Top Border</span>|
  									contents:Provide the width of the border above the visible surface.
  								)}}
  								
  								{{helpNode(
  									header:<span class=cmdDialog>Bottom Border</span>|
  									contents:Provide the width of the border below the visible surface.
  								)}}

  								{{helpNode(
  									header:<span class=cmdDialog>Side Border</span>|
  									contents:Provide the width of the border to the left and right of the visible surface.
  								)}}

  						)}}

  						{{helpNode(
  							header:<span class=cmdDialog>Bar</span>|
  							contents:
  								Define the size of the bar.

  								{{helpNode(
  									header:<span class=cmdDialog>Bar Width</span>|
  									contents:Provide the width of the bar.
  								)}}

  								{{helpNode(
  									header:<span class=cmdDialog>Bar Height</span>|
  									contents:Provide the height of the bar.
  								)}}
  						)}}
  				)}}


  				{{helpNode(
  					header:<span class=cmdDialogButton>OK</span>|
  					contents:Accept the current settings, and build a projection screen.
  				)}}

  				{{helpNode(
  					header:<span class=cmdDialogButton>Cancel</span>|
  					contents:Discard any changes, exit the command, don't create or edit any projection screens.
  				)}}
  		)}}


  		{{helpNode(
  			header:### Place the screen|
  			id:projscreenmakeplace|
  			contents:
  				![[ProjScreenMake-Results.png|FloatRight]]
  				Place the screen in modelspace.  It is created as a block.  Don't explode it.

  				The created projection screen block can be edited, using the command ProjScreenEdit.
  		)}}
  )}}


---

# ProportionalStretch Command


# ProportionalStretch
Move groups of objects by proportional amounts




---

# Protate Command


# Protate
Rotate a panel by 90deg



{{note(text:All panel commands must be run from a drawing started from the "AVG PANEL MAKER.dwt" file.)}}
![[Protate-Results.png|FloatRight]]
Immediately rotates the selected panel by 90 degrees in the clockwise direction.
All engraving will also be rotated with the panel, so you probably want to rotate before doing any labelling.


## Things you probably want to do with the panel

	- Configure the connectors on the panel
	- Add custom connectors to the panel (custom box panels only)
	- Move connectors on the panel (custom box panels only)
	- Rotate connectors on the panel (custom box panels only)
	- Delete connectors from the panel (custom box panels only)
	- Clone the panel to create a duplicate
	- Rename the panel
	- Label the panel
	- Label connectors on the panel
	- Create links between connectors
	- Delete all engraving from the panel
	- Prep the panel for engraving


---

# PTDCalc Command


# PTDCalc
Perform a throw-distance calculation for a projector



An unfinished command, the end goal of which I have seemingly forgotten.
I believe that after inputting information in the {{headerLink(text:PTDCalc dialog|id:ptdcalcdlg)}},
it would create a cross-section drawing of the projector situation,

like <a href="http://www.projectorcentral.com/projection-calculator-pro.cfm">Projector Central's calculator</a>.



{{helpNode(
	header:### The PTDCalc dialog|id:ptdcalcdlg|
	contents:
		![[PTDCalc-Dialog.png|FloatRight]]
		Depending on the current mode, various sections of the dialog will be disabled.
		These sections ought to be updating whenever you make a change to other properties.
		
		
		{{helpNode(
			header:<span class=cmdDialog>Mode</span>|
			contents:
				Select the calculation mode, what value you are solving for.
				Select from:
					
						- <span class=cmdDialog>Unknown Throw Distance</span>
						- <span class=cmdDialog>Unknown Screen Size</span>
						- <span class=cmdDialog>Unknown Lens Throw Ratio</span>
					
				
		)}}

		{{helpNode(
			header:<span class=cmdDialog>Aspect Ratio</span>|
			contents:
				Select the aspect ratio from:
					
						- <span class=cmdDialog>4:3</span>
						- <span class=cmdDialog>16:9</span>
						- <span class=cmdDialog>16:10</span>
						- <span class=cmdDialog>Custom</span>
					
				If you select Custom, you must provide a new value in the field.
				
		)}}

		{{helpNode(
			header:<span class=cmdDialog>Screen</span>|
			contents:
				Define the physical dimensions of the screen:
					
						- <span class=cmdDialog>Height</span>
						- <span class=cmdDialog>Diagonal</span>
						- <span class=cmdDialog>Width</span>
					
					These fields are supposed to update when you supply a value,
					but I haven't figured out how to make them do it reliably.
				
		)}}

		{{helpNode(
			header:<span class=cmdDialog>Lens</span> <span class=cmdDialog>Throw Ratio</span>|
			contents:
				Provide the throw ratio for the lens.
		)}}

		{{helpNode(
			header:<span class=cmdDialog>Throw Distance</span>|
			contents:
				Provide the desired throw distance for the projector.
		)}}
)}}


{{helpNode(
	header:### Results|
	contents:
		![[PTDCalc-Results.png|FloatRight]]
		As stated above, the end goal would likely be a cross-section of the projector.
		Right now, all you get is the dialog to the right.
)}}


---

# PublishSheetList Command


# PublishSheetList
`= this.blurb `



More documentation of the PublishSheetList Command


---

# PullGear Command


# PullGear
Update a functional block from the source drawing

---
## Use
In AutoCAD, a block is resident to a specific drawing, meaning that changes made to the block in a drawing are not reflected in other instances of the block in other drawings, or in the source drawing.
PullGear allows you to update a local functional gear block definition to match the library definition.
PullGear is effectively the opposite of PushGear.

---
## Procedure
---

### Select the gear to update from the library
Select a piece of functional gear that you want updated.

The selected functional block will be updated to match the library definition, and if there are more than 1 instance of the selected block in the current drawing,	you will be presented with the marking dialog:

---
### The marking dialog
![[PullGearConfirmation.png]]
If you opt to mark the blocks,	each instance of the affected block will be enclosed within a revcloud on the layer "AV_BadGearCheck".


---

# PullListDirect Command


# PullListDirect
`= this.blurb `



More documentation of the PullListDirect Command


---

# PurgeAll Command


# PurgeAll
Purge all unused entities from the drawing



Perform a complete purge of all unused elements from the current drawing. The following categories will be entirely purged:

- Blocks
- Detail View Style
- Dimension Styles
- Groups
- Layers
- Linetypes
- Materials
- Mline Styles
- Multileader Styles
- Plot Styles
- Section View Styles
- Shapes
- Table Styles
- Text Styles
- Visual Styles




Equivalent to running `Purge`, selecting the All option, and choosing Yes to "Purge Everything?".


---

# PurgeAQME Command


# PurgeAQME
`= this.blurb `



More documentation of the PurgeAQME Command


---

# PushFrameInfoToLayout Command


# PushFrameInfoToLayout
Push the info stored in a funcframe out to a layout



![[FuncFrameInfo.png|floatLeft]]
![[LayoutInfo.png|FloatRight]]
Select a functional frame,
and if there is a layout tab with a matching drawing name,
its title block will be updated with the information from the selected frame.
Opposite of the command GetInfoForLayout.


---

# PushGear Command


## PushGear
Sends an altered functional block to the correct location, overwriting an existing block

---
In AutoCAD, a block is resident to a specific drawing,
meaning that changes made to the block in a drawing are not reflected in other instances of the block in other drawings, or in the source drawing.
PushGear allows you to update the library definition of a functional gear block.

---
<span class=cmdPrompt>Select the gear to push to the library:</span> Select an existing functional block.
The block will be saved to the correct location in the library, overwriting the existing block definition, if it exists.

<span class=cmdPrompt>Created a block of size 38.117Kb</span> The command prompt now tells you the size of the block, which is of no value whatsoever to anybody.
{{note(text:This will NOT overwrite existing blocks in other drawings, that's not how blocks work.)}}

---
The following items cannot be pushed:
-  Cardframes
- Flipped gear
	


---

# PutAllGear Command


# PutAllGear
Place one of every piece of functional gear



![[PutAllGear.png|Full]]
Places one instance of every functional gear block in our library, into the current drawing.
It is not generally a good idea to do this, as it takes a long time, adds a lot of stuff to your drawing that you probably won't use, and is very likely to crash AutoCAD.
Reasons this command would get used:
- Identify problem blocks which may not insert for others when using PutGear
- See, at a glance, what a number of blocks look like together.
- Identify strange blocks that people have made that don't quite conform to the functional block standards *cough**cough* DV *cough**cough*.



---

# PutConnector Command


# PutConnector 
Place a single connector block into a functional drawing.
![[PutConn.png|FloatLeft]]
A dialog will be displayed asking for the connector type.
The connector type will be applied to the attribute in the center of the connector.
The connector block's dimensions match that of a connector on a MakeGear component.
The insertion point of the connector block is in the center of the block.
With the grid, there should be no problem placing the connector where required.


---

# PutDevice Command


# PutDevice
Allow the user to select a device, and place it in space at a specified scale and some other stuff ^5f2ed0

#todo reference shared DevMan dependence note
>[!NOTE]
>This command requires that this drawing be part of a DeviceManager project.

>[!NOTE]
>SetDrawingScaleType will be automatically run if needed at the start of the command.

---
## Procedure
- Select device
- Specify labelling options
- Specify placement options
- Place the device(s)

---
## PutDevice Dialog
![[PutDevice-Dialog.png|FloatRight]]Select a device type and placement options

<span class=cmdDialog>Devices</span>
>Lists the devices as defined in DeviceManager.

<span class=cmdDialog>Device Info</span>
>Lists all info for the currently seleted device.

<span class=cmdDialog>Labelling</span>
>During device placement, you can have the option to label the placed device blocks.
>This tool will auto-increment, starting at "Start #", and avoiding duplicate labels in the current drawing.

<span class=cmdDialog>Use ID</span>
>By default, when using PutDevice, you are placing unlabelled device blocks.
>Checking this box will activate auto-incrementing ID labels for the placed device blocks.

<span class=cmdDialog>Prefix</span>
>Provide an optional prefix.  This can be any character. This will go at the start of the label, because that's what a prefix is.

<span class=cmdDialog>Suffix</span>
>Provide an optional suffix. This can be any character. This will go at the end of the label, because that's what a suffix is.


<span class=cmdDialog>Start #</span>
>Provide a starting number.  The auto-incrementing labeller will start at this number.

<span class=cmdDialog>Include</span>
>Allows you to place power and comm symbols, and add backbox and height information, to the device blocks during placement.
>All of this information is from the device definition.


<span class=cmdDialog>Symbol Side</span>
>If power and comm symbols are being placed, this controls the side of the device block on which the symbols will be placed.

<span class=cmdDialog>Box</span>
>It may be useful to contain the placed device block, power & comm symbols, and attributes within a box, for clarity on the drawing.

<span class=cmdDialog>Box</span>
>Draws a rectangular polyline around the placed objects.

<span class=cmdDialog>Wipeout</span>
>Also creates a wipeout of the same size as the Box, which will occlude things behind/under the placed objects.

<span class=cmdDialog>MLeader</span>
>There isn't always room to place all of your devices directly within a specific area. In those cases, it may be helpful to define the device location with a leader.

<span class=cmdDialog>MLeader</span>
>Will create an MLeader during device placement.

<span class=cmdDialogButton>Manage Devices</span>
>Launches the command DeviceManager.

<span class=cmdDialogButton>Set DwgScaleType</span>
>Launches the command SetDrawingScaleType.

<span class=cmdDialogButton>OK</span>
>Accept the current device selection and placement options, and proceed to the device placement process.

<span class=cmdDialogButton>Cancel</span>
>Exit the dialog, don't place any devices.

---
## Device Placement
Devices can be placed on their own (#Normal Placement), or with a leader

### Normal Placement
<span class=cmdPrompt>Specify insertion point for next device or &lt;End>:</span>
>Select the desired location for the device.
>You are placing the device block by it's center point.

### Leader Placement
<span class=cmdPrompt>Specify leader point or [Undo/End]&lt;End>:</span>
>Select points on the leader.  You are starting at the arrow end of the leader.
>Upon ending the leader, the device block will be placed at the end of the leader.


<span class=cmdPrompt>Undo</span>
>Remove the previously selected point from the leader line.

<span class=cmdPrompt>End</span>
>Press <span class=keyboardKey>E</span>, or press <span class=keyboardKey>Enter</span> to end placement.

<span class=keyboardKey>Escape</span>
>Will Cancel the command, but will leave all placed devices.



---

## Things you probably want to do to the devices


- Update individual devices, based upon changes made to device definitions.
- Change individual device settings.
- Link some device blocks.
- Dump a list of devices from the current drawing, using one of the following:
	- DeviceLister.``
	- DeviceListerSorted.
	- DeviceListerFromFunc.``

- Device blocks are also used in the following functional drawing export tools:

- CableLister
- CableLister2
- CablePullSchedule
- GearLister

	


---

# PutFrame Command


# PutFrame
Place a layout frame in modelspace



## The PutFrame dialog
![[PutFrameDialog.png|FloatRight]]

	<dl>
		<dt><span class=cmdDialog>Room Number:</span></dt>
		<dd>If the frame contains only devices in a single room, provide the name number here.</dd>
		
		<dt><span class=cmdDialog>Room Name:</span></dt>
		<dd>If the frame contains only devices in a single room, provide the name name here.</dd>
		
		<dt><span class=cmdDialog>Drawing Number:</span></dt>
		<dd>Provide a drawing number here, in the format "AV-###".
		This is the minimum requirement for creating a functional frame.</dd>
		
		<dt><span class=cmdDialog>Drawing Type:</span></dt>
		<dd>Provide a drawing type here.  This is the least important piece of information.</dd>

		<dt><span class=cmdDialogButton>OK</span></dt>
		<dd>Accept the values and store them in the newly created functional frame.</dd>

		<dt><span class=cmdDialogButton>Cancel</span></dt>
		<dd>Exit the command, don't push these changes into the functional frame.</dd>
	</dl>



![[PutFrames.png|FloatRight]]
The information stored in the functional frame is used in the following commands:
	
		- MakeLayoutFromLayoutFrames
		- PushFrameInfoToLayout
		- GetInfoForLayout
		- MissingLayouts
		- Bubbler
		- The bubble option in single or multi cables.
		- DwgNumSwap
	



This is a much simpler and worse version of the command PutFrames.
{{devNote(text:This command should probably die)}}


---

# PutFrames Command


# PutFrames
Place multiple functional frames into model space



## The PutFrames dialog
![[PutFramesDialog.png|FloatRight]]

	<dl>
		<dt><span class=cmdDialog>Starting State</span></dt>
		<dd>
			<dl>
				<dt><span class=cmdDialog>Starting DWG #:</span></dt>
				<dd>Supply the drawing number for the first functional frame.</dd>

				<dt><span class=cmdDialog>Suffix:</span></dt>
				<dd>Supply the suffix for the first functional frame.</dd>
			</dl>
		</dd>

		<dt><span class=cmdDialog>Dimensions</span></dt>
		<dd>
			<dl>
				<dt><span class=cmdDialog>Rows:</span></dt>
				<dd>Supply the number of rows of frames you would like to create.</dd>

				<dt><span class=cmdDialog>Frames per row:</span></dt>
				<dd>Supply the number of frames you would like to create in each row.</dd>
			</dl>
		</dd>

		<dt><span class=cmdDialog>DWG Increment</span></dt>
		<dd>Controls when the Drawing number will be incremented.
		By default, this is set to "By row", which will cause each row to be all one drawing number.
		</dd>

		<dt><span class=cmdDialog>Suffix Increment</span></dt>
		<dd>Controls when the suffix will be incremented.
		By default, this is set to "By frame",
		which will cause each new frame to be the next suffix.
		A new row causes the suffix to reset to the provided Suffix value.
		</dd>
		
		<dt><span class=cmdDialogButton>OK</span></dt>
		<dd>Accept the values and create functional frames as per the settings.</dd>

		<dt><span class=cmdDialogButton>Cancel</span></dt>
		<dd>Exit the command, don't create any functional frames.</dd>
	</dl>

	Upon accepting the values in the dialog, you must place the frames into modelspace.



![[PutFrames.png|FloatRight]]
The information stored in the functional frame is used in the following commands:
	
		- MakeLayoutFromLayoutFrames
		- PushFrameInfoToLayout
		- GetInfoForLayout
		- MissingLayouts
		- Bubbler
		- The bubble option in single or multi cables.
		- DwgNumSwap
	



This is a superior version of the command PutFrame.

{{devNote(text:Placement of functional frames should be fixed based upon the drawing name.
This would simplify layout viewport locating, but might cause serious problems for users, I don't know.)}}


---

# PutGear Command


# PutGear
Select and insert functional gear block
![[PutGearFromPart.png]]


<span class=cmdDialog>Type</span> - Select what type of block you are placing.  Select from the following:
	
- Functional - Anything connected.
- Accessory - Additional items to the system.

Based upon your selection, the "Manufacturer" and "Model" lists will have different options.

	
Select a manufacturer in the list on the left.
Select a model in the list in the center.
If you would like to insert an icon with the block, check the "Use Icon" toggle, and select an icon block.  PutIcon will also allow for insertion of icons.
If you do not see the piece of gear that you require, press the <span class=cmdDialogButton>MakeGear</span> button, which will launch the MakeGear command.
Upon clicking the <span class=cmdDialogButton>OK</span> button, you will be able to place the selected block into your drawing.
The basepoint of the block will be the midpoint of the end of the first input connector, even if there is no connector at that position.


"Functional" gear will be placed on the layer "AVG_Equipment".
"Accessory" gear will be placed on the layer "AVG_Equipment_Accessories".


---
## PutGear Array
![[PutGear-Array-Dialog.png]]
You are also able to place gear in an array.  The array settings are edited in the PutGear Array dialog.
Specify the desired number of rows and columns, and the desired row and column spacing.
You may also create cables with the array.  The assumption is that you are creating an array of speakers, so the cables are on the Audio layer.


---
## Things that should be true for all pieces of functional gear
See GearLister for why this stuff matters.

- All gear should be placed on the grid.  That is, the block's insertion point is on a grid point.
- All gear should be placed on the layer "AVG_Equipment".  (This is handled internally by PutGear.)
- All gear blocks should be named in the following pattern:  "MANUFACTURER ~ MODEL.dwg", and should be stored in the folder "...\Engineering Cad Standards\Blocks\Functionals\MANUFACTURER\.
(This is handled internally by MakeGear.)
- All gear should be placed entirely within a functional frame.  (CardFrames which have been made partial are an exception.)
- All gear should be placed entirely within a Location Box.  (CardFrames which have been made partial are an exception.)
- All gear should have a device block placed nearby.


---

# PutIcon Command


# PutIcon
Select and insert functional icon




![[PutIconDialog.png|FloatRight]]
Select an icon from the list.
Upon clicking the <span class=cmdDialogButton>OK</span> button, you will be able to place the selected icon into your drawing.
The block will be placed on the layer "AVG_Equipment"


## Why the heck does this exist?
PutIcon was originally intended to be a way of inserting icons with the gear during PutGear,
ensuring a certain proximity between the gear and icon.  The original intent was that the icon blocks would be graphical representations of the actual objects, such as cameras, projectors, etc.
This would ensure that the functional blocks always follow the same pattern, and nobody is trying to put connectors on the side of graphical touch panel blocks and pass them off as gear blocks.


---

# PutLink Command


# PutLink
Create a link, pear or oval



In rigging, a link is an oval or pear shaped ring,
for the purpose of linking multiple rigging things.

## Procedure

	
		- Select link in dialog
		- Place the link into modelspace
	


## The Link Selector dialog
![[PutLink-Dialog.png|FloatRight]]

	<dl>
		<dt><span class=cmdDialog>Link Style:</span></dt>
		<dd>Select from Oval or Pear style link.</dd>

		<dt><span class=cmdDialog>Size:</span></dt>
		<dd>Select the size from the drop-down.
		This size represents the cross-sectional diameter of the link.</dd>

		<dt><span class=cmdDialog>Placement:</span></dt>
		<dd>During placement, you can place based on the Lower or Upper point on the link.</dd>

		<dt><span class=cmdDialog>Starting Orientation:</span></dt>
		<dd>A link may be placed either flat, or on end.</dd>
		<dd>"-" represents the link flat.</dd>
		<dd>"|" represents the link on end.</dd>

		<dt><span class=cmdDialog>Fat End:</span></dt>
		<dd>If you are placing a Pear style link,
		one end is fatter than the other.
		Set the fat/skinny orientation here.
		</dd>

		<dt><span class=cmdDialogButton>OK</span></dt>
		<dd>Place the link as currently specified.</dd>

		<dt><span class=cmdDialogButton>Cancel</span></dt>
		<dd>Exit the command, place no link.</dd>
	</dl>



## Place the link into modelspace
![[PutLink-Results.png|FloatRight]]
Place the link into modelspace.
The "Node" snap mode will be activated in order to facilitate alignment with other rigging components.

The link will be placed as a block.  It can be moved, copied, rotated, etc, as needed.

{{note(text:You are placing the rigging component as if you are looking at the front of a rigging situation.
You will need to adjust your view so that this is the case and works.
Some forms of UCS manipulation will not play well with the rigging Put* commands,
if you stick to "View" -> "3d View" -> "Top"/"Right"/etc, you should be okay.)}}


## Other Rigging/Mech Commands

	 MechCount, for counting mechanical stuff
	 - PutShackle
		- PutTurnbuckle
		- PutSling
		- RiggingStack
		- RiggingStack3d
		- MechMember
		- BoltPutter

## Related Commands
```dataview
TABLE WITHOUT ID
	link(file.link, commandName) AS " ", blurb as ""
FROM "AutoCAD Command Reference"
WHERE contains(categories, this.categories[0]) AND commandName != this.commandName
```



---

# PutPart Command


# PutPart
`= this.blurb `



More documentation of the PutPart Command


---

# PutPatchBay Command


# PutPatchBay
Create and place a master patchbay




---

# PutPatchPoint Command


# PutPatchPoint
Place a patch point (or multiple) in the functional drawing




---

# PutRackGear Command


# PutRackGear
Place rack-mount gear into a rack drawing


## Procedure
Many different styles of rack-mount gear can be placed into a rack,
using the PutRackGear command.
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
>In the MakeGear dialog, during creation, you can set the component's RU height.  This value is used here.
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
- Change the settings of a placed rack
- Create power distribution in the rack
- List the gear in a rack

---
## Related Commands
```dataview
LIST FROM "AutoCAD Command Reference" where contains(categories, this.categories[0])
```

---

# PutSFP Command



# PutSFP Command
---
Create an SFP module to be placed 'within' a cardframe
![[SFPSelector Dialog.png]]
Select the desired SFP module in the list. If the one you want is not there, let Jacob know, and he'll let you know what needs to happen.

<span class=cmdDialog>Search</span>
> Type any value here, and the list of selectable modules will be filtered to only include those who match the search criteria

<span class=cmdDialogButton>OK</span>
> Proceed to placement. You are placing the SFP module as if it were equipment placed through `PutGear`. Alignment settings may impede your placement, be sure to disable `aLign` mode for easier placement.


SFP modules are blocks like equipment blocks. Unlike cardframe blocks, SFP module blocks may be freely copied through the drawing as needed without negatively affecting GearLister Command results

---

# PutShackle Command


# PutShackle
Place a 3d shackle

In rigging, a shackle is round or oval loop with a removable pin,
for the purpose of linking multiple rigging things.

---
## Procedure
- #Select shackle in dialog
- #Place the shackle into ModelSpace

---
## Select shackle in dialog
![[PutShackle-Dialog.png|FloatRight]]Define the shackle:

<span class=cmdDialog>Shackle Style:</span>
>Select either Anchor or Chain.

<span class=cmdDialog>Size:</span>
>Select the size from the drop-down.
>This size represents the cross-sectional diameter of the shackle.

<span class=cmdDialog>Placement:</span>
>During placement, you can place based on the Lower or Upper point on the shackle.

<span class=cmdDialog>Starting Orientation:</span>
>A shackle may be placed either flat, or on end.
>>"-" represents the shackle flat.
>>"|" represents the shackle on end.

<span class=cmdDialog>Pin:</span>
>The pin end of the shackle is either at the bottom, or the top.
>Set the pin orientation here.

<span class=cmdDialogButton>OK</span>
>Place the shackle as currently specified.

<span class=cmdDialogButton>Cancel</span>
>Exit the command, place no shackle.

---
## Place the shackle into modelspace
![[PutShackle-Results.png|FloatRight]]The "Node" snap mode will be activated in order to facilitate alignment with other rigging components.

The shackle will be placed as a block.  It can be moved, copied, rotated, etc, as needed.















> [!NOTE] Placement Note
> You are placing the rigging component as if you are looking at the front of a rigging situation. You will need to adjust your view so that this is the case and works. Some forms of UCS manipulation will not play well with the rigging **put** *  commands, if you stick to "View" -> "3d View" -> "Top"/"Right"/etc, you should be okay.


## Related Commands
```dataview
TABLE WITHOUT ID
	link(file.link, commandName) AS " ", blurb as ""
FROM "AutoCAD Command Reference"
WHERE contains(categories, this.categories[0]) AND commandName != this.commandName
```

---

# PutSling Command


# PutSling
Place a 3d sling

In rigging, a sling is a piece of wire rope with thimbles on the ends.

---
## Procedure
- #Select and Configure the Sling
- #Place the sling into modelspace

---
## Select and Configure the Sling
![[PutSling-Dialog.png|FloatRight]] Define the sling:

<span class=cmdDialog>Wire Rope Diameter:</span>
>Select the wire rope diameter from the drop-down.

<span class=cmdDialog>Sling Length</span>
>Specify the total length of the sling, in inches.

<span class=cmdDialog>Upper Termination</span>
<span class=cmdDialog>Lower Termination</span>
>Specify the upper and lower termination. Select from the following:	
>- Thimble
>- Open Socket
>- Closed Socket

<span class=cmdDialog>Placement:</span>
>During placement, you can place based on the Lower or Upper point on the sling.

<span class=cmdDialog>Starting Orientation:</span>
>A sling may be placed either flat, or on end.
>"-" represents the sling flat.
>"|" represents the sling on end.

<span class=cmdDialog>Twist</span>
>A sling could have it's ends twisted relative to each other.
>If you would like this, check the box here.

<span class=cmdDialogButton>OK</span>
>Place the sling as currently specified.

<span class=cmdDialogButton>Cancel</span>
>Exit the dialog, place no sling.

---
## Place the sling into modelspace
![[PutSling-Results.png|FloatRight]]Place the sling into modelspace.
The "Node" snap mode will be activated in order to facilitate alignment with other rigging components.

The sling will be placed as a block.  It can be moved, copied, rotated, etc, as needed.

{{note(text:You are placing the rigging component as if you are looking at the front of a rigging situation.
You will need to adjust your view so that this is the case and works.
Some forms of UCS manipulation will not play well with the rigging Put* commands,
if you stick to "View" -> "3d View" -> "Top"/"Right"/etc, you should be okay.)}}

## Related Commands
```dataview
TABLE WITHOUT ID
	link(file.link, commandName) AS " ", blurb as ""
FROM "AutoCAD Command Reference"
WHERE contains(categories, this.categories[0]) AND commandName != this.commandName
```


---

# PutTurnbuckle Command


# PutTurnbuckle
Place a 3d turnbuckle



In rigging, a turnbuckle is a variant-length link.

## Procedure

	
		- Select turnbuckle in dialog
		- Place the turnbuckle into modelspace
	


## The Turnbuckle Selector dialog
![[PutTurnbuckle-Dialog.png|FloatRight]]

	<dl>
		<dt><span class=cmdDialog>Thread Diameter:</span></dt>
		<dd>Select the thread diameter from the drop-down.</dd>

		<dt><span class=cmdDialog>Take-Up</span></dt>
		<dd>The take-up is the amount of variation available on this turnbuckle.
		Select the take-up from the drop-down.</dd>
		
		<dt><span class=cmdDialog>Placement:</span></dt>
		<dd>During placement, you can place based on the Lower or Upper point on the turnbuckle.</dd>

		<dt><span class=cmdDialog>Starting Orientation:</span></dt>
		<dd>A turnbuckle may be placed either flat, or on end.</dd>
		<dd>"-" represents the turnbuckle flat.</dd>
		<dd>"|" represents the turnbuckle on end.</dd>

		<dt><span class=cmdDialog>Twist</span></dt>
		<dd>A turnbuckle could have it's ends twisted relative to each other.
		If you would like this, check the box here.</dd>

		<dt><span class=cmdDialogButton>OK</span></dt>
		<dd>Place the turnbuckle as currently specified.</dd>

		<dt><span class=cmdDialogButton>Cancel</span></dt>
		<dd>Exit the command, place no turnbuckle.</dd>
	</dl>



## Place the turnbuckle into modelspace
![[PutTurnbuckle-Results.png|FloatRight]]
Place the turnbuckle into modelspace.
The "Node" snap mode will be activated in order to facilitate alignment with other rigging components.

The turnbuckle will be placed as a block.  It can be moved, copied, rotated, etc, as needed.

{{note(text:You are placing the rigging component as if you are looking at the front of a rigging situation.
You will need to adjust your view so that this is the case and works.
Some forms of UCS manipulation will not play well with the rigging Put* commands,
if you stick to "View" -> "3d View" -> "Top"/"Right"/etc, you should be okay.)}}

## Other Rigging/Mech Commands

	
		- MechCount, for counting mechanical stuff
		- PutShackle
		- PutLink
		- PutSling
		- RiggingStack
		- RiggingStack3d
		- MechMember
		- BoltPutter
	


---

# RackGearFromFunc Command


# RackGearFromFunc
`= this.blurb `



More documentation of the RackGearFromFunc Command


---

# RackLister Command


# RackLister
List all rack-mount devices found in a rack



![[RackLister-Results.png|FloatRight]]
Select a rack,
and it's components,
and a list of the selected components will be extracted to a text file.


---

# ReactorViewer Command


# ReactorViewer
Look at the reactors which are attached to objects in the current drawing



An easy means of viewing the reactors resident in the current drawing,
or the editor.


---

# RemoveAllObjectReactors Command


# RemoveAllObjectReactors
Remove all object reactors from all objects



"Reactors" are an AutoCAD concept whereby the AutoCAD application can cause objects to react to various events in the application itself.
The reactors were being used at one point to link cables with their siblings, with their labels, with their bubbles, etc.
These connections can start to step on each other, making it very difficult to troubleshoot problems.

One of the ways of dealing with this problem was to remove all object reactors from every object in the drawing.
RemoveAllObjectReactors performs that specific task, leaving all objects without any reactors.


---

# ReplaceDeviceIDs Command


# ReplaceDeviceIDs
`= this.blurb `



More documentation of the ReplaceDeviceIDs Command


---

# RequestFabrication Command


# RequestFabrication
`= this.blurb `



More documentation of the RequestFabrication Command


---

# ResetAllRiserData Command


# ResetAllRiserData
Reset All hunks of information taken from a floorplan for riser building




---

# ResetRiserData Command


# ResetRiserData
Reset selected hunks of information taken from a floorplan for riser building



![[ResetRiserData-Dialog.png|FloatRight]]
Allows for the easy deleting of data from a riser drawing.

<dl>
	<dt><span class=cmdDialog>Level Info</span></dt>
	<dd>
		Information about riser and device levels
		<dl>
			
			<dt><span class=cmdDialog>RiserLevels</span></dt>
			<dd>The generic levels available for devices</dd>

			<dt><span class=cmdDialog>DeviceLevels</span></dt>
			<dd>The specific level associations for each device type</dd>
		</dl>
	</dd>

	<dt><span class=cmdDialog>Scanned Info</span></dt>
	<dd>
		Information scanned from the floorplan drawing files.
		Selecting any of these will cause the items beneath them to also be selected.
		<dl>
			<dt><span class=cmdDialog>FloorplanFiles</span></dt>
			<dd>The list of floorplan files from which the room and device information will be scanned</dd>

			<dt><span class=cmdDialog>AllRoomsInfo</span></dt>
			<dd>The list of all room handles, along with their block names</dd>

			<dt><span class=cmdDialog>RoomsByFloor</span></dt>
			<dd>The listing of each floor, and the order of the rooms within it</dd>

			<dt><span class=cmdDialog>AllDevicesInfo</span></dt>
			<dd>The list of all device handles, along with their device info, and the room handle they are found within</dd>

			<dt><span class=cmdDialog>DevicesByRoom</span></dt>
			<dd>The list of all rooms, and what devices are found within</dd>

			<dt><span class=cmdDialog>DeviceConnections</span></dt>
			<dd>The list of all devices, and their conduit connections</dd>
		</dl>
	</dd>
</dl>


---

# RevAdd Command


# RevAdd
Push rev info into all layouts in this drawing



## Procedure
![[RevAdd-Dialog.png|FloatRight]]
Provide a revision number and an issue.
Provide a date in the format "MM/DD/YY",
or click the calendar button to select a date.
Upon clicking <span class=cmdDialogButton>OK</span>,
a revision block will be placed above the last one on each layout in the current drawing.

![[RevAdd-Results.png|FloatLeft]]


---

# RevCombiner Command


# RevCombiner
Combine 2 revision objects into 1



![[RevCombiner-Before.png|FloatLeft]]
![[RevCombiner-After.png|FloatRight]]

Combines two overlapping revision clouds into a single revision cloud.
Designed to work with WRev clouds,
and works with RevScale.


>[!WARNING]
>Setting the revision scale using RevScale is very important, ESPECIALLY IN PLAN DRAWINGS, because if the scale is 1, and you are in a metric plan, where the bubble is thousands of units large, the function that divides the generated box shits the bed.  Your drawing WILL crash!



---

# RevisionManager Command


# RevisionManager
Manage revisions on all sheets in the current drawing




{{helpNode(header:## Use|
	contents:
		RevisionManager manages a revision list across all drawings for a given project (same folder),
			and simplifies the assignment of revisions to individual sheets in the current drawing.
		Upon assigning revisions to sheets, and pressing <span class=cmdDialogButton>OK</span>, 
			all sheets in the current drawing will have their revisions updated to match the assigments from the dialog.
)}}
		
{{helpNode(header:## Procedure|
	contents:
		Revisions may be added or edited from the {{headerLink(text:main RevisionManager dialog|id:revmandlg)}}, 
			editing of revisions takes place in the {{headerLink(text:Revision Information dialog|id:revinfodlg)}}.
		Individual sheets from the current drawing may be selected in the {{headerLink(text:main RevisionManager dialog|id:revmandlg)}},
		in order to assign revisions to them.  Assignment takes place in the {{headerLink(text:Revision Assigment dialog|id:revassdlg)}}.
		
		{{helpNode(header:### The Main RevisionManager dialog|id:revmandlg|
			contents:
				![[RevisionManager-MainDialog.png|FloatRight]]
				
				{{helpNode(header:<span class=cmdDialog>Revisions</span>|
					contents:
						Displays a list of all the revisions available to be assigned to sheets.
						{{helpNode(header:<span class=cmdDialogButton>Add</span>|
							contents:
								Add a new revision to the list of revisions.
								Launches the {{headerLink(text:Revision Information dialog|id:revinfodlg)}} with the next available revision number.
						)}}
						
						{{helpNode(header:<span class=cmdDialogButton>Edit</span>|
							contents:
								Edit an existing revision's information.
								Launches the {{headerLink(text:Revision Information dialog|id:revinfodlg)}} with the selected revision's information.
						)}}
				)}}
				
				{{helpNode(header:<span class=cmdDialog>Sheets</span>|
					contents:
						Displays a list of all sheets in the current drawing, and the shows which of the 20 most recent revisions are assigned to each sheet.
						{{helpNode(header:<span class=cmdDialogButton>Select All</span>|
							contents:
								Select all sheets in the "Sheets" list.
						)}}
						
						{{helpNode(header:<span class=cmdDialogButton>Assign Revisions</span>|
							contents:
								Launches the {{headerLink(text:Revision Assigment dialog|id:revassdlg)}} for the sheets currently selected.
						)}}
				)}}
				
				{{helpNode(header:<span class=cmdDialogButton>OK</span>|
					contents:
						Save all changes made to the revision list out to the .xml file in the current drawing's directory.
						
						Apply the current revision assignments to all sheets in the drawing.
				)}}
				
				{{helpNode(header:<span class=cmdDialogButton>Cancel</span>|
					contents:
						Discard any changes made to either the revision list, or the assignments to sheets, and return to the drawing.
				)}}
		)}}
		
		{{helpNode(header:### The Revision Information dialog|id:revinfodlg|
			contents:
				![[RevisionManager-RevInfoDialog.png|FloatRight]]
				Display and allow editing of the issue and date for an individual revision.
				
				{{helpNode(header:<span class=cmdDialog>Rev#</span>|
					contents:
						Represents the revision number.  This value cannot be edited by the user, and is automatically generated for each new revision.
				)}}
				
				{{helpNode(header:<span class=cmdDialog>Issue</span>|
					contents:
						Represents the name of the revision.  
						This value will need to fit within the confines of the revision block on the titleblock, so be concise.
				)}}
				
				{{helpNode(header:<span class=cmdDialog>Date</span>|
					contents:
						Represents the date of issue for this revision.  The date format is MM/DD/YY.
						Pressing the calendar button to the right of the field allows you to select the date in an interactive calendar.
				)}}
				
				{{helpNode(header:<span class=cmdDialogButton>OK</span>|
					contents:
						Accept the changes made to the revision, and return to the {{headerLink(text:main RevisionManager dialog|id:revmandlg)}},
						where the revision list will be refreshed.
				)}}
				
				{{helpNode(header:<span class=cmdDialogButton>Cancel</span>|
					contents:
						Discard any changes made to the revision, and return to the {{headerLink(text:main RevisionManager dialog|id:revmandlg)}}.
				)}}
		)}}
		
		{{helpNode(header:### The Revision Assigment dialog|id:revassdlg|
			contents:
				![[RevisionManager-RevAssignerDialog.png|FloatRight]]
				The assignment of revisions to specific sheets occurs here.
				
				{{helpNode(header:<span class=cmdDialog>Revisions</span>|
					contents:
						This list of checkboxes represents each of the revisions from the revision list.
						Assign a revision to the previously selected sheet(s) by checking the box.
						If a specific revision is assigned to only some of the selected sheets, the red asterix will be displayed next to that revision.
						
						Only changes will be recorded from this dialog.
				)}}
				
				{{helpNode(header:<span class=cmdDialogButton>OK</span>|
					contents:
						Accept the revision assignment changes made, and apply them to the selected sheets.
						Return to the {{headerLink(text:main RevisionManager dialog|id:revmandlg)}},
						where the revision list will be refreshed.
				)}}
				
				{{helpNode(header:<span class=cmdDialogButton>Cancel</span>|
					contents:
						Discard any changes made to the revision assignments, 
						and return to the {{headerLink(text:main RevisionManager dialog|id:revmandlg)}}.
				)}}
		)}}
		
		{{helpNode(header:### Results|id:revmanresults|
			contents:
				![[RevisionManager-Results.png|FloatRight]]
				Revisions will be automatically created for each sheet in the current drawing.
		)}}
		
)}}


---

# RevisionScaleOverride Command


# RevisionScaleOverride
`= this.blurb `



More documentation of the RevisionScaleOverride Command


---

# RevManTable Command


# RevManTable
`= this.blurb `



More documentation of the RevManTable Command


---

# RevScale Command


# RevScale
Set the revision scale



![[RevScale-Dialog.png|FloatRight]]
Sets the scale for WRev clouds.


{{warning(text:Setting the revscale is very important,
ESPECIALLY IN PLAN DRAWINGS, because if the scale is 1,
and you are in a metric plan, where the bubble is thousands of units large,
the function that divides the generated box shits the bed.  Your drawing WILL crash!)}}


---

# RiggingStack Command


# RiggingStack
Create a rigging stack flat



Define and place a stack of rigging components,
selecting from shackle, link, turnbuckle, and sling.

## Procedure

	
		- Define the rigging stack in dialog.
		- Place the rigging stack into space.
	


## Define the rigging stack in dialog
![[RiggingStack-Dialog.png|FloatRight]]
You are selecting and configuring items on the left, and placing them into the stack on the right.
You are going to be building the stack from either the bottom or the top, to the other.
	<dl>
		<dt><span class=cmdDialog>Input</span></dt>
		<dd>

	  		<dl>
	  			<dt><span class=cmdDialog>Item Type</span></dt>
	  			<dd>Select the item type from the following:
	  				
	  					- Shackle
	  					- Turnbuckle
	  					- Sling
	  					- Link
	  				
	  				The selected item type will change the operation of the rest of the input side:
	  				<dl>
						
						![[RiggingStack-Dialog-Shackle.png|FloatRight]]
	  					<dt>Shackle</dt>
	  					<dd>
							<dl>
								<dt><span class=cmdDialog>Style:</span></dt>
								<dd>Select either Anchor or Chain.</dd>

								<dt><span class=cmdDialog>Size:</span></dt>
								<dd>Select the size from the drop-down.
								This size represents the cross-sectional diameter of the shackle.</dd>

								<dt><span class=cmdDialog>Pin Up:</span></dt>
								<dd>The pin end of the shackle is either at the bottom, or the top.
								Set the pin orientation here.
								</dd>
							</dl>
	  					</dd>

	  					
	  					![[RiggingStack-Dialog-Turnbuckle.png|FloatRight]]
	  					<dt>Turnbuckle</dt>
	  					<dd>
	  						<dl>
								<dt><span class=cmdDialog>Thread Diam:</span></dt>
								<dd>Select the thread diameter from the drop-down.</dd>

								<dt><span class=cmdDialog>Take-Up</span></dt>
								<dd>The take-up is the amount of variation available on this turnbuckle.
								Select the take-up from the drop-down.</dd>

								<dt><span class=cmdDialog>Twist</span></dt>
								<dd>A turnbuckle could have it's ends twisted relative to each other.
								If you would like this, check the box here.</dd>
							</dl>
	  					</dd>

	  					
						![[RiggingStack-Dialog-Sling.png|FloatRight]]
	  					<dt>Sling</dt>
	  					<dd>
							<dl>
								<dt><span class=cmdDialog>Wire Rope Diameter:</span></dt>
								<dd>Select the wire rope diameter from the drop-down.</dd>

								<dt><span class=cmdDialog>Upper Termination</span> & <span class=cmdDialog>Lower Termination</span></dt>
								<dd>Specify the upper and lower termination.
								Select from the following:
									
										- Thimble
										- Open Socket
										- Closed Socket
									
								</dd>
								
								<dt><span class=cmdDialog>Sling Length</span></dt>
								<dd>Specify the total length of the sling, in inches.
								If this field is left empty, the sling is considered to be a wildcard length,
								and it's length will be set during placement, based upon the target length
								</dd>

								<dt><span class=cmdDialog>Twist</span></dt>
								<dd>A sling could have it's ends twisted relative to each other.
								If you would like this, check the box here.</dd>
							</dl>
	  					</dd>
	  					
	  					
	  					![[RiggingStack-Dialog-Link.png|FloatRight]]
	  					<dt>Link</dt>
	  					<dd>
							<dl>
								<dt><span class=cmdDialog>Style:</span></dt>
								<dd>Select from Oval or Pear style link.</dd>

								<dt><span class=cmdDialog>Size:</span></dt>
								<dd>Select the size from the drop-down.
								This size represents the cross-sectional diameter of the link.</dd>

								<dt><span class=cmdDialog>Fat End Up:</span></dt>
								<dd>If you are placing a Pear style link,
								one end is fatter than the other.
								Set the fat/skinny orientation here.
								</dd>
							</dl>
	  					</dd>
	  					
	  				</dl>
	  			</dd>

	  			
	  			
	  			![[RiggingStack-Dialog.png|FloatRight]]

	  			<dt><span class=cmdDialog>Build Direction</span></dt>
	  			<dd>Select the direction in which you would like to build the stack.
	  			You can select from the following:
	  			
	  				- Top-Down
	  				- Bottom-Up
	  			
	  			The build direction controls at which end the current component will be added to the stack.</dd>

	  			<dt><span class=cmdDialogButton>Add To Stack</span></dt>
	  			<dd>Adds the currently configured component from the "Input" side into the stack.
	  			The stack will be re-generated to show any changes that are necessary to the stack.</dd>
	  		</dl>
	  	</dd>


	  	<dt><span class=cmdDialog>Target Length:</span></dt>
	  	<dd>If you are building a stack of known length, provide the length here.
	  	If your stack contains a wildcard sling, its length will be set to the remainder, after all other components are used.
	  	</dd>

	  	<dt><span class=cmdDialog>Stack</span></dt>
	  	<dd>Displays the current contents of the stack.</dd>

	  	<dt><span class=cmdDialogButton>Delete</span></dt>
	  	<dd>Remove the currently selected component from the rigging stack.</dd>

	  	<dt><span class=cmdDialogButton>Clear</span></dt>
	  	<dd>Delete all components from the rigging stack.</dd>

	  	<dt><span class=cmdDialog>Starting Orientation:</span></dt>
	  	<dd>Defines whether the first component in the stack is flat, or on end.
	  	The component orientation will cascade through the stack whenever a change is made.</dd>


	  	<dt><span class=cmdDialog>Current Length:</span></dt>
	  	<dd>Reports on the current combined length of all components in the stack.
	  	Wildcard sling length is ignored for this number.</dd>

	  	<dt><span class=cmdDialog>Length Remaining</span></dt>
	  	<dd>Reports on the difference between the current length, and the target length.</dd>

	  	<dt><span class=cmdDialogButton>OK</span></dt>
	  	<dd>Accept the current stack configuration, and place it in modelspace.</dd>

	  	<dt><span class=cmdDialogButton>Cancel</span></dt>
	  	<dd>Exit the command, place no rigging stack.</dd>
	</dl>




## Place the rigging stack into space
![[RiggingStack-Results.png|FloatRight]]
Place the rigging stack into modelspace.
The "Node" snap mode will be activated in order to facilitate alignment with other rigging components.

The individual components of the rigging stack will be placed as blocks.  They can be moved, copied, rotated, etc, as needed.

{{note(text:You are placing the rigging components as if you are looking at the front of a rigging situation.
You will need to adjust your view so that is the case and works.
Some forms of UCS manipulation will not play well with the rigging Put* commands,
if you stick to "View" -> "3d View" -> "Top"/"Right"/etc, you should be okay.)}}


## Other Rigging/Mech Commands

	
		- MechCount, for counting mechanical stuff
		- PutShackle
		- PutLink
		- PutSling
		- PutTurnbuckle
		- RiggingStack3d
		- MechMember
		- BoltPutter
	


---

# RiggingStack3d Command


# RiggingStack3d
Place a rigging stack using 2 point selection in 3d



Define and place a stack of rigging components,
selecting from shackle, link, turnbuckle, and sling.
Then place them in modelspace by selecting 2 3d points which represent the end points of the stack.

## Procedure

	
		- Define the rigging stack in dialog.
		- Place the rigging stack into space.
	


## Define the rigging stack in dialog
![[RiggingStack3d-Dialog.png|FloatRight]]
You are selecting and configuring items on the left, and placing them into the stack on the right.
You are going to be building the stack from either the bottom or the top, to the other.
	<dl>
		<dt><span class=cmdDialog>Input</span></dt>
		<dd>

	  		<dl>
	  			<dt><span class=cmdDialog>Item Type</span></dt>
	  			<dd>Select the item type from the following:
	  				
	  					- Shackle
	  					- Turnbuckle
	  					- Sling
	  					- Link
	  				
	  				The selected item type will change the operation of the rest of the input side:
	  				<dl>
						
						![[RiggingStack-Dialog-Shackle.png|FloatRight]]
	  					<dt>Shackle</dt>
	  					<dd>
							<dl>
								<dt><span class=cmdDialog>Style:</span></dt>
								<dd>Select either Anchor or Chain.</dd>

								<dt><span class=cmdDialog>Size:</span></dt>
								<dd>Select the size from the drop-down.
								This size represents the cross-sectional diameter of the shackle.</dd>

								<dt><span class=cmdDialog>Pin Up:</span></dt>
								<dd>The pin end of the shackle is either at the bottom, or the top.
								Set the pin orientation here.
								</dd>
							</dl>
	  					</dd>

	  					
	  					![[RiggingStack-Dialog-Turnbuckle.png|FloatRight]]
	  					<dt>Turnbuckle</dt>
	  					<dd>
	  						<dl>
								<dt><span class=cmdDialog>Thread Diam:</span></dt>
								<dd>Select the thread diameter from the drop-down.</dd>

								<dt><span class=cmdDialog>Take-Up</span></dt>
								<dd>The take-up is the amount of variation available on this turnbuckle.
								Select the take-up from the drop-down.</dd>

								<dt><span class=cmdDialog>Twist</span></dt>
								<dd>A turnbuckle could have it's ends twisted relative to each other.
								If you would like this, check the box here.</dd>
							</dl>
	  					</dd>

	  					
						![[RiggingStack-Dialog-Sling.png|FloatRight]]
	  					<dt>Sling</dt>
	  					<dd>
							<dl>
								<dt><span class=cmdDialog>Wire Rope Diameter:</span></dt>
								<dd>Select the wire rope diameter from the drop-down.</dd>

								<dt><span class=cmdDialog>Upper Termination</span> & <span class=cmdDialog>Lower Termination</span></dt>
								<dd>Specify the upper and lower termination.
								Select from the following:
									
										- Thimble
										- Open Socket
										- Closed Socket
									
								</dd>
								
								<dt><span class=cmdDialog>Sling Length</span></dt>
								<dd>Specify the total length of the sling, in inches.
								If this field is left empty, the sling is considered to be a wildcard length,
								and it's length will be set during placement, based upon the target length
								</dd>

								<dt><span class=cmdDialog>Twist</span></dt>
								<dd>A sling could have it's ends twisted relative to each other.
								If you would like this, check the box here.</dd>
							</dl>
	  					</dd>
	  					
	  					
	  					![[RiggingStack-Dialog-Link.png|FloatRight]]
	  					<dt>Link</dt>
	  					<dd>
							<dl>
								<dt><span class=cmdDialog>Style:</span></dt>
								<dd>Select from Oval or Pear style link.</dd>

								<dt><span class=cmdDialog>Size:</span></dt>
								<dd>Select the size from the drop-down.
								This size represents the cross-sectional diameter of the link.</dd>

								<dt><span class=cmdDialog>Fat End Up:</span></dt>
								<dd>If you are placing a Pear style link,
								one end is fatter than the other.
								Set the fat/skinny orientation here.
								</dd>
							</dl>
	  					</dd>
	  					
	  				</dl>
	  			</dd>

	  			
	  			
	  			![[RiggingStack-Dialog.png|FloatRight]]

	  			<dt><span class=cmdDialog>Build Direction</span></dt>
	  			<dd>Select the direction in which you would like to build the stack.
	  			You can select from the following:
	  			
	  				- Top-Down
	  				- Bottom-Up
	  			
	  			The build direction controls at which end the current component will be added to the stack.</dd>

	  			<dt><span class=cmdDialogButton>Add To Stack</span></dt>
	  			<dd>Adds the currently configured component from the "Input" side into the stack.
	  			The stack will be re-generated to show any changes that are necessary to the stack.</dd>
	  		</dl>
	  	</dd>


	  	<dt><span class=cmdDialogButton>Get Span</span></dt>
	  	<dd>Click this button to define the span which will be covered with the current stack.
	  	You will be asked to select a starting and ending point.
	  	These are both 3d points in modelspace.
	  	Once a span has been defined, it's length will be shown below,
	  	and the <span class=cmdDialogButton>OK</span> button will be activated.</dd>

	  	<dt><span class=cmdDialog>Target Length:</span></dt>
	  	<dd>Once a span has been defined, it's length will be shown here.
	  	</dd>

	  	<dt><span class=cmdDialog>Stack</span></dt>
	  	<dd>Displays the current contents of the stack.</dd>

	  	<dt><span class=cmdDialogButton>Delete</span></dt>
	  	<dd>Remove the currently selected component from the rigging stack.</dd>

	  	<dt><span class=cmdDialogButton>Clear</span></dt>
	  	<dd>Delete all components from the rigging stack.</dd>

	  	<dt><span class=cmdDialog>Starting Orientation:</span></dt>
	  	<dd>Defines whether the first component in the stack is flat, or on end.
	  	The component orientation will cascade through the stack whenever a change is made.</dd>


	  	<dt><span class=cmdDialog>Current Length:</span></dt>
	  	<dd>Reports on the current combined length of all components in the stack.
	  	Wildcard sling length is ignored for this number.</dd>

	  	<dt><span class=cmdDialog>Length Remaining</span></dt>
	  	<dd>Reports on the difference between the current length, and the target length.</dd>

	  	<dt><span class=cmdDialogButton>OK</span></dt>
	  	<dd>Accept the current stack configuration, and place it in modelspace.
	  	This button will not be active until a span has been defined.</dd>

	  	<dt><span class=cmdDialogButton>Cancel</span></dt>
	  	<dd>Exit the command, place no rigging stack.</dd>
	</dl>




## Place the rigging stack into space
![[RiggingStack-Results.png|FloatRight]]
Place the rigging stack into modelspace.
The "Node" snap mode will be activated in order to facilitate alignment with other rigging components.

The individual components of the rigging stack will be placed as blocks.  They can be moved, copied, rotated, etc, as needed.

{{note(text:You are placing the rigging components as if you are looking at the front of a rigging situation.
You will need to adjust your view so that is the case and works.
Some forms of UCS manipulation will not play well with the rigging Put* commands,
if you stick to "View" -> "3d View" -> "Top"/"Right"/etc, you should be okay.)}}


## Other Rigging/Mech Commands

	
		- MechCount, for counting mechanical stuff
		- PutShackle
		- PutLink
		- PutSling
		- PutTurnbuckle
		- RiggingStack
		- MechMember
		- BoltPutter
	


---

# RKPower Command


# RKPower
Add power to a rack elevation drawing




Draw a single power cable, to connect components in a rack drawing.
The created cable can be terminated with a power strip, or adjacent text


## Procedure
![[RKPower-Results.png|FloatRight]]

	<dl>
		<dt><span class=cmdPrompt>Specify first point or [Plug(start)/End]<End>: </span></dt>
		<dd>Specify a starting point.</dd>

		<dt><span class=cmdPrompt>Specify next point or [Plug(start)/Strip/Text/Undo/End]<End>: </span></dt>
		<dd>Specify the next point for the cable, or choose an option:

			<dl>
				<dt><span class=cmdPrompt>Plug</span></dt>
				<dd>Change which end of the cable will get the plug.</dd>

				<dt><span class=cmdPrompt>Strip</span></dt>
				<dd>Place a power strip.
				The next selected point will be the last point on the cable,
				and the start of the power strip.
				You will then be prompted for the other end of the power strip.
				</dd>

				<dt><span class=cmdPrompt>Text</span></dt>
				<dd>End the cable with text.
				The next selected point will be the last point on the cable,
				and the edge of the text.
				You will be presented with the MText editor interface.
				</dd>

				<dt><span class=cmdPrompt>Undo</span></dt>
				<dd>Undo the previous point selection,
				removing the previous point from the cable.</dd>

				<dt><span class=cmdPrompt>End</span></dt>
				<dd>End the cable without any adornment.
				Pressing <span class=keyboardKey>Enter</span> will cause this to happen as well.</dd>
			</dl>
		</dd>
	</dl>


---

# RoomSpecificFunctionals Command


# RoomSpecificFunctionals
Create room-specific functionals as driven by a spreadsheet



The RBC Waterpark project included hundreds of small rooms, each of them being 1 of 11 different room types.
It was specified that we needed to generate a separate functional drawing for each individual room.
This sounded like a lot of work, so I took the following steps:


	- Created the functional drawing "AV-300 Functionals.dwg".
	This drawing is home to all of the functional drawings for all room types.
	

	![[RoomSpecificFunctionals-TemplateLayoutTabs.png|FloatRight]]
	- Created another drawing file called "AV-300 Functionals - Individual Rooms.dwg".
	In this drawing, I XRefed the main functional drawing,
	and created what I called my "template layouts",
	one for each room type, focused on that room type's functional drawing.
	The "xx" at the start and end of each layout name makes them easier to find and delete later.
	

	![[RoomSpecificFunctionals-RoomSpreadsheet.png|FloatRight]]
	- Obtained a list of all the rooms in the project.
	Stored it in an Excel spreadsheet, in the same folder as the drawings.

	
	- Created a list of each room type, the original drawing to use, and their description, in AutoLISP.
	This information will be used later to pull everything together.
	
	![[RoomSpecificFunctionals-RoomAssociationsInLisp.png|Full]]

	- <a href="http://www.Aligned Vision Group.com/_internal/autocad/images/Typing-Furious.gif">Coding.<a>
	- <a href="http://www.Aligned Vision Group.com/_internal/autocad/images/Typing-Fire.gif">Coding..<a>
	- <a href="http://www.Aligned Vision Group.com/_internal/autocad/images/Typing-FaceSmash.gif">Coding...<a>




![[RoomSpecificFunctionals-RoomSelectDialog.png|FloatRight]]

Now there's a tool, called RoomSpecificFunctionals.
I open up the " - Individual Rooms.dwg" file, and save it as a specific floor.
I can run RoomSpecificFunctionals,
and it will display the room selector dialog.
I can select multiple rooms, and press <span class=cmdDialogButton>OK</span>, and the required layouts will be created from the templates.


{{note(text:Perhaps this command could be used on other similar project made of typical rooms.
The only part that would really need to change would be the room/name associations,
but they could fairly easily be moved to a separate sheet in the Excel document.)}}

{{note(text:Upon trying to run RoomSpecificFunctionals for the third time,
it crashed.  When I tracked down the error, it was suddenly having trouble dealing with the data from Excel,
so I went looking into the Excel file, and it had changed.
Project Management had taken seen this room types file, and decided it would be useful, and made changes.
This broke my code.  Either agree with PM about the format of the file, or don't tell them about it.)}}

{{note(text:Typical rooms barely ever stay typical.  Just saying...)}}


---

# RoomZoomToer Command


# RoomZoomToer
`= this.blurb `



More documentation of the RoomZoomToer Command


---

# ScanManyDecora Command


# ScanManyDecora
`= this.blurb `



More documentation of the ScanManyDecora Command


---

# SDLabel Command


# SDLabel
Source/Destination label.  Free-MText label that goes \"on\" a cable, near a connector or beside a label block



Along with wire labels,
which will be exported to create real cable labels,
functional wires should also be labelled in such a way that the destination is clear,
even if the cable joins a bundle, or routes through a bubble.
SDLabel creates these labels.


![[SDLabels.png|FloatRight]]
## Procedure

	
		- Select a cable
			OR
			Select a point
		- If you selected a point, Specify a direction
		- Specify a label, or use the AutoTexter mode to generate the labels
		- Repeat, or press <span class=keyboardKey>Enter</span> to end labelling
	



## Prompts

	<dl>
	<dt><span class=cmdPrompt>Select a cable or label or [Point/Autotext/Exit]<Exit>:</span></dt>
		<dd>Select a cable.
		The label will be created at the end of the cable closest to the point selected.
		It's direction will be infered from the cable's points.
		</dd>

		Or, you may have changed to <span class=cmdPrompt>Point</span> mode,

		![[SDLabelSide.png|FloatRight]]
		<dt><span class=cmdPrompt>Select a point or [Object/Autotext/Exit]<Exit>:</span></dt>
		<dd>Select a point.  You will then need to specify whether you are labelling an input or an output.
		This is useful for labelling connections on a piece of gear without any cables.
		</dd>
		
		
		<dt><span class=cmdPrompt>Point</span> or <span class=cmdPrompt>Object</span></dt>
		<dd>Change the object selection mode between point selection, and cable/label selection.</dd>
		
		<dt><span class=cmdPrompt>Normal</span></dt>
		<dd>Only available when in Autotext mode, this will change to normal mode,
		where you will provide the entire contents of the label at label creation.</dd>
		
		<dt><span class=cmdPrompt>Autotext</span></dt>
		<dd>Only available when in Normal mode, this will change to Autotexter mode, 
		where you provide prefix, suffix and number information, and the labels are automatically generated and incremented.</dd>
		
		<dt><span class=cmdPrompt>Options</span></dt>
		![[AutoTexter-Dialog.png|FloatRight]]
		<dd>Launches the Autotext options dialog, where prefix, suffix, and number information are provided.				
			<dl>
				<dt><span class=cmdDialog>Prefix:</span></dt>
				<dd>Supply a constant prefix.
				This prefix will be used at the beginning of all generated labels.</dd>

				<dt><span class=cmdDialog>Suffix:</span></dt>
				<dd>Supply a constant suffix.
				This suffix will be used at the end of all generated labels.</dd>
				
				<dt><span class=cmdDialog>Add Spaces</span></dt>
				<dd>Check this box to add spaces between the prefix, number, and suffix.</dd>

				<dt><span class=cmdDialog>Preview</span></dt>
				<dd>A preview of the first composed string will be displayed here, for preview purposes.</dd>

				<dt><span class=cmdDialog>Increment:</span></dt>
				<dd>Supply an amount by which the numerical component will be incremented at each step.
				The default value is 1, but you may provide any integer, even negative numbers.</dd>

				<dt><span class=cmdDialogButton>OK</span></dt>
				<dd>Upon accepting the current settings, you will proceed to the labelling stage.</dd>
			</dl>
		</dd>
		
		<dt><span class=cmdPrompt>Exit</span></dt>
		<dd>End the labelling process.  Pressing <span class=keyboardKey>Enter</span> or <span class=keyboardKey>Cancel</span> will also end the command.</dd>
		
		
		<dt>
	</dl>

	Upon creating the text, the text editor interface will be activated,
	and you are able to specify whatever label is required.


This command is a simpler version of SDLabels


---

# SDLabels Command


# SDLabels
Label both ends of some cables with source-destination labels



Along with wire labels,
which will be exported to create real cable labels,
functional wires should also be labelled in such a way that the destination is clear,
even if the cable joins a bundle, or routes through a bubble.
SDLabels creates these labels.


![[SDLabels.png|FloatRight]]
## Procedure

	
		- Specify a start and end label
		- Click <span class=cmdDialogButton>Apply Labels</span>
		- Select a cable. the labels will be created immediately,
		and you will be returned to the dialog.
		- Repeat, or click <span class=cmdDialogButton>End Labelling</span> to end labelling
	



![[SDLabelsDialog.png|FloatRight]]
## The SDLabels dialog

	<dl>
		<dt><span class=cmdDialog>From:</span></dt>
		<dd>The text here will be placed on the close end of the selected cable.</dd>

		<dt><span class=cmdDialog>To:</span></dt>
		<dd>The text here will be placed on the far end of the selected cable.</dd>

		<dt><span class=cmdDialogButton>Apply Labels</span></dt>
		<dd>Go label a cable.</dd>

		<dt><span class=cmdDialogButton>End Labelling</span></dt>
		<dd>Close the dialog and stop labelling.</dd>
	</dl>


This command is a more complex version of SDLabel


---

# Search Command


# Search
Search tool, allows selection of text, mtext, functional blocks



## Procedure

<span class=cmdPrompt>Select search item or [Search]:</span> Select an item to search for,
or press <span class=keyboardKey>Enter</span> to supply a search term.

<span class=cmdPrompt>Search:</span> You pressed enter, supply a search term.

OR, select a Text, MText, or functional gear block in a functional drawing.
If you select Text or MText, the contents of the text will be used as the search term.
If you select a functional gear block, the block's name will be used for the search term.


The search term will be used for a Google search in your default browser.


---

# SelBy Command


# SelBy





---

# SelectBy Command


# SelectBy





---

# SeparateEngraveAndCut Command


# SeparateEngraveAndCut
`= this.blurb `



More documentation of the SeparateEngraveAndCut Command


---

# SetDrawingScaleType Command


# SetDrawingScaleType
Set the drawing scale type for the current drawing



![[SetDrawingScaleType-Dialog.png|FloatRight]]
PutDevice depends upon having a scale for block placement.
SetDrawingScaleType allows this scale to be set.



Select from the following drawing types:

	- General
	- Functional
	- Riser
	- Plan - Metric
	- Plan - Imperial
	- Custom



{{note(text:SetDrawingScaleType will be automatically run if needed at the start of the following commands:


	- PutDevice
	- RevAdd
	- <span style="text-decoration: line-through;">
			WRev
		</span>...Not yet...


)}}


---

# SetProject Command


# SetProject
Set project information for this drawing, or push it into others.

## Use
It can be very useful to store project information in the drawing.
This information can be shared between drawings, and used within other commands.

- Set the project information in the SetProject dialog, which will update the titleblocks.
- Use the project information in {{headerLink(text:other commands|id:setpothercmds

## Procedure
- Gather the proper project information.
- Use **SetProject** to set the information in the AV-000 drawing.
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




---

# SetRevLayer Command


# SetRevLayer
Set a rev layer as the current layer



![[SetRevLayer-Dialog.png|FloatRight]]
Select a revision layer for use with WRev,
or create a new numbered revision layer, by clicking <span class=cmdDialogButton>New</span>,
and providing a number in the adjacent field.

Upon clicking <span class=cmdDialogButton>OK</span>, the layer will be set,
and if <span class=cmdDialog>Freeze other rev layers</span> is checked,
all other "AVG_REV_#" layers will be frozen.


---

# SetScale Command


# SetScale
Set Viewport & dimscale values.  User selects a viewport, scale is set



Set a viewport scale, and set DIMSCALE to the correct value to work with the viewport scale.


---

# SetViewportScale Command


# SetViewportScale
`= this.blurb `



More documentation of the SetViewportScale Command


---

# ShowAllConnections Command


# ShowAllConnections
Show the conduit connections as temporary geometry




---

# ShowOtherEndOfCable Command


# ShowOtherEndOfCable
Find the other end of a cable that traverses a bubble




	<dl>
		<dt><span class=cmdPrompt>Select the cable whose other end you would like to see:</span></dt>
		<dd>Select a cable which traverses a bubble,
		and the view will be panned to show the other end of the cable highlighted.</dd>
		<dd>You can continue selecting cables to see their other end,
		until you press <span class=keyboardKey>Enter</span> or <span class=keyboardKey>Esc</span>.</dd>
	</dl>


---

# ShowStartupTimingReport Command


# ShowStartupTimingReport
Show timed startup tags



Show a dialog detailing the amount of time various things took to load.
Likely useless, since the move to a compiled tool package.


---

# SingleCable Command


# SingleCable
Draw a single cable
![[CableTypePicker.png|FloatRight]]Draw a single cable for a functional drawing.  You may also be looking for MultiCable.
First, select the type of cable that is required.  This controls the layer on which the cable will be drawn.  It also has an effect on the options available later in this command.

>[!NOTE]
>This list of cable layers may need to be revisited


---
## Normal Operation

<span class=cmdPrompt>Specify first point or [Arrow/sPare/Connector]:</span>Next, select a starting point for the cable.

<span class=cmdPrompt>Specify next point or [Bubble/Arrow/sPare/Connector/aNtenna/Undo/End]&lt;End>:</span>
![[SingleCable.png|FloatRight]]

Keep selecting subsequent points, until the cable gets to where you want it.
As points are selected, they will be added to the cable that's being built.  Grid and GridSnap are both turned on to ensure that cables are always on the grid.
Ortho mode is also turned on to ensure that cables are only drawn on the cardinal directions.

The previously selected point can be undone using the <span class=cmdPrompt>Undo</span> option.  You cannot undo jumping through a bubble.

The cable can be terminated by using the <span class=cmdPrompt>End</span> option.  Pressing <span class=keyboardKey>Enter</span> will have the same effect.


![[SingleCableSpline.png|FloatRight]]
<span class=cmdPrompt>Spline</span>
After selecting the first point, the user has the option of changing the cable to a spline cable.
You can only ever use this option after you have selected the first point, and before you select the second.  You cannot undo back to this point to use this option.
Once Spline mode has been selected, it cannot be turned off for the current cable.  Spline cables are not allowed to traverse bubbles.


---
## Cable Terminators
There are a number of block objects which can be placed onto the ends of the cables at creation time.

### Arrows
![[CArrow.png|FloatRight]]
<span class=cmdPrompt>Arrow</span> creates an arrow at the start or end of a cable.
The arrow block is placed on the same layer as the cable.
Upon placing the arrow, allows the user to specify a note next to the arrow as MText.
This can also be accomplished using the command CArrow.
Usually represents the cable coming from other trades, such as "Telco by others".
<span class=cmdPrompt>Arrow</span>is an available option on all cable types.

### Spare
![[CSpare.png|FloatRight]]<span class=cmdPrompt>sPare</span> creates a spare symbol at the start or end of a cable.
The spare block is placed on the same layer as the cable.
This can also be accomplished using the command CSpare.
Represents the cable being unused but remaining as a spare.
<span class=cmdPrompt>sPare</span>is an available option on all cable types.

### Connector
![[SingleCableConnector.png|FloatRight]]<span class=cmdPrompt>Connector</span> creates a connector at the start or end of a cable.
Upon placing the connector, allows the user to specify a connector type.
This connector type is stored in an attribute in the connector, which can be changed at any time.
The connector block is the same size as a connector on a piece of gear.
The connector block is placed on the layer "AVG_Equipment", the same as functional blocks.
Represents a connector on the end of a cable.
<span class=cmdPrompt>Connector</span>is an available option on all cable types.

### Antenna ![[SingleCableAntenna.png|FloatRight]]
<span class=cmdPrompt>aNtenna</span> creates an antenna block at the start or end of a cable.
Unlike all other cable terminators, the antenna needs to end up on a vertical section of cable.
The antenna block is placed on the same layer as the cable.
Represents a passive antenna connected directly to a receiver.
<span class=cmdPrompt>aNtenna</span>is only available on audio cable types.

### IR Bud
![[SingleCableIR.png|FloatRight]]
<span class=cmdPrompt>Ir</span> creates an IR Radiator block at the start or end of a cable.
The connector block is placed on the layer "AVG_Equipment", the same as functional blocks.
The IR Radiator block includes an attribute beneath the block which can be used to apply a label to the radiator.
<span class=cmdPrompt>Ir</span>is only available on control cable types.

### Wallwart
![[SingleCableWallwart.png|FloatRight]]
<span class=cmdPrompt>Wallwart</span> creates a wallwart block at the start or end of a cable.
Upon placing the connector, allows the user to specify a label for the wallwart, which will be applied to a multi-line attribute in the block.
This can also be accomplished using the command WallWart.
The wallwart block is placed on the layer "AVG_Equipment", the same as functional blocks.
<span class=cmdPrompt>Wallwart</span>is only available on power cable types.

### U-Ground
![[SingleCableUGround.png|FloatRight]]
<span class=cmdPrompt>uGround</span> creates a U-Ground block at the start or end of a cable.
The wallwart block is placed on the layer "AVG_Equipment", the same as functional blocks.
<span class=cmdPrompt>uGround</span>is only available on power cable types.

---
## SingleCables and Bubbles
>[!NOTE]
>Bubbles require functional frames

Existing functional reference bubbles can be traversed with SingleCable objects.
At any point in the creation of the cable, the user can click in the center of an existing bubble, and the view will be automatically panned to the matching bubble.
The rest of the cable should be drawn as per normal.

New bubbles can also be created during cable drawing using the option <span class=cmdPrompt>Bubble</span>.

<span class=cmdPrompt>Point where the first bubble should be placed:</span>
>Specify a location for the first bubble.  This will be very close to the last point chosen in the cable.

<span class=cmdPrompt>Point where the second bubble should be placed:</span>
>Specify a location for the second bubble.  This should be in a different FuncFrame than the first.

---
## Behind the scenes 
#todo Move this section to Concepts
Cable objects are simple polyline entities on an Aligned Vision Group cable layer.
Until they are labelled, or routed through a reference bubble, in which case, shit gets heavy.

- A cables which is labelled will have an association with the label block objects which were created.  This allows other tools to know which labels belong to which cables.
- Each half of a cable which is routed through a reference bubble will have an association with each other, as well as the bubble.  This allows other tools to know which cables are paired together.

Because of these reasons, there are a number of things to keep in mind while working with cables:

- Never copy a cable which has been labelled.  This will cause duplicate associations, and unpredictable behaviour when trying to label the new, "unlabelled" cables.  Use FuncCopy instead.
- Never copy a cable which goes through a bubble.  Even if you copy both ends, it's still asking for trouble.  Use FuncCopy instead.
- Never delete one end of a cable that goes through a bubble.  This creates a "broken cable", as the leftover cable has a reference to a deleted object.  Delete both cables at once.
- Never attempt to change the bubble through which a cable is routed.


---
## Things you probably want to do to the cables

- LOOP / DeLoop.
- Apply labels.
- Find or fix broken cables.
- Find unlabelled cables.


---

# SortLayouts Command


# SortLayouts
Sort all layout tabs alphanumerically



Instantly sorts all layout tabs into alphabetical order.


---

# SourceDestinationLabels Command


# SourceDestinationLabels
`= this.blurb `



More documentation of the SourceDestinationLabels Command


---

# SpkrPlan Command


# SpkrPlan
Perform a speaker coverage calculation of an area as selected by the user, draw speakers and coverage circles ^10441f

Placing speakers in a plan drawing can be a pain in the butt.
SpkrPlan's purpose is to simplify the process of specifying and creating a grid of speakers.

>[!NOTE]
>This command requires that this drawing be part of a DeviceManager project.

>[!NOTE]
>SetDrawingScaleType will be automatically run if needed at the start of the command.

---
## Procedure
- Specify Speaker Plan settings in the SpeakerPlanner dialog
- Place the speaker grid in modelspace


---
### The Speaker Planner dialog
![[SpkrPlan-Dialog.png|FloatRight]]

#### Speaker Properties
Select the speaker properties

<span class=cmdDialog>Device Type:</span>
>Select the specific device type. This list is populated by the project's DeviceManager definitions.

<span class=cmdDialog>Ceiling Height:</span>
>Specify the height at which the speakers are to be mounted, in the units of the current drawing.

<span class=cmdDialog>Head Height:</span>
>Specify a reasonable head height, in the units of the current drawing. This value is used later for figuring out overlaps.

<span class=cmdDialog>Dispersion Angle:</span>
>Specify the dispersion angle of the speaker, in degrees.

---
#### Overlap Options
Speakers will be placed such that their sound fields will overlap by a specified amount, at a specified height. These settings are specified here.

<span class=cmdDialog>Edge-Center</span>
>The circles will overlap such that the edge of one circle is touching the center of the circle next to it.

<span class=cmdDialog>% Fill</span>
>Provide a % value in the adjacent edit box.  The speakers will be placed such that the coverage circles overlap by the specified percentage of the circle's diameter.

<span class=cmdDialog>Edge-Edge</span>
>The circles just touch at the edges.

<span class=cmdDialog>Head Height</span>
>The calculated overlap will occur at the supplied head height.

<span class=cmdDialog>Floor</span>
>The calculated overlap will occur at the floor.


---
#### Drawing Options
>Regardless of what overlap options are set, you have the option of drawing coverage circles at Head Height and Floor. Check the box for each circle you want drawn.


---
#### Placement Options
Specify the way in which speakers will be placed.

##### Array Mode
<span class=cmdDialog>Simple</span>
>Will create an array of the size specified in <span class=cmdDialog>Array Size</span>, and the spacing will be decided by the <span class=cmdDialog>Speaker Properties</span>.

<span class=cmdDialog>SmartFill</span>
>You will select a closed polyline in ModelSpace, which represents the boundary of a room or space, and based upon the settings in <span class=cmdDialog>Speaker Properties</span>, a speaker grid will be calculated and placed within the polyline.
><span class=cmdDialog>Array Size</span> settings are ignored in this mode.

<span class=cmdDialog>StupidFill</span>
>You will select a closed polyline in ModelSpace, which represents the boundary of a room or space, and based upon the settings in <span class=cmdDialog>ArraySize</span>, a speaker grid will be calculated and placed within the polyline. <span class=cmdDialog>Speaker Properties</span> are ignored in this mode for grid placement, but are still used for drawing speaker coverage.

<span class=cmdDialogButton>?</span>
>Opens a help dialog with short explanations for each of the array modes.


##### Array Size
In "Simple" and "StupidFill" modes,
you specify the desired array size in the <span class=cmdDialog>Rows:</span> and <span class=cmdDialog>Columns:</span> fields.


##### Array Base Point
in "Simple" mode, the array will be be placed from a single point.
This point represents either a corner, or the center,
of the bounding box of the calculated coverage.

- <span class=cmdDialog>TL</span> - Top-Left corner
- <span class=cmdDialog>TR</span> - Top-Right corner
- <span class=cmdDialog>MC</span> - Middle-center
- <span class=cmdDialog>BL</span> - Bottom-Left corner
- <span class=cmdDialog>BR</span> - Bottom-Right corner





<span class=cmdDialog>Insert Size:...</span>
>Feedback of the current insert scale for devices.

<span class=cmdDialogButton>Set DwgScaleType</span>
>Launches SetDrawingScaleType in order to change the current placement scale for devices.

<span class=cmdDialogButton>OK</span>
>Accept the current settings in the dialog,
and proceed to speaker array placement.

<span class=cmdDialogButton>Cancel</span>
>Exit the dialog, and place no speakers.



---
### Place the speaker grid in modelspace
Upon clicking <span class=cmdDialogButton>OK</span> on the Speaker Planner dialog,
you will be tasked with placing the speaker grid into modelspace.
The specific procedure depends on the Array Mode:


Simple
>Select a point.  This point represents the point on the bounding rectangle, as specified in <span class=cmdDialog>Array Base Point</span>.

StupidFill
>Select a closed, rectangular polyline

SmartFill
>Select a closed polyline, or previously created plan room


The specified speakers will be created in a grid,
along with the desired coverage circles.
The newly placed speaker blocks will have an ID of "#",
ready to be labelled.

---
## Things you probably want to do to the speakers
- Change the device settings
- Update the speakers based upon changes to DeviceManager
- Label the speakers
- Link the speakers to each other



---

# SpkrPlanOld Command


# SpkrPlanOld
Perform a speaker coverage calculation of an area as selected by the user, draw speakers and coverage circles



Placing speakers in a plan drawing can be a pain in the butt.
SpkrPlanOld's purpose is to simplify the process of specifying and creating a grid of speakers.


{{note(text:This command creates bad scaling in most situations.
It can be fixed manually, but you should probably just use the slightly better version,
SpkrPlan)}}

## Procedure

	
		- Specify Speaker Plan settings in the Speaker Planner dialog
		- Place the speaker grid in modelspace
	


## The Speaker Planner dialog
![[SpkrPlan-Dialog.png|FloatRight]]

	<dl>
		<dt><span class=cmdDialog>Speaker Properties</span></dt>
		<dd>
			Select the speaker properties
				<dl>
					<dt><span class=cmdDialog>Device Type:</span></dt>
					<dd>This is just a text field on the actual SpkrPlanOld dialog.
					Specify a value for the TAG attribute in the placed speakers.</dd>
					
					<dt><span class=cmdDialog>Ceiling Height:</span></dt>
					<dd>Specify the height at which the speakers are to be mounted,
					in the units of the current drawing.</dd>

					<dt><span class=cmdDialog>Head Height:</span></dt>
					<dd>Specify a reasonable head height,
					in the units of the current drawing.
					This value is used later for figuring out overlaps.</dd>

					<dt><span class=cmdDialog>Dispersion Angle:</span></dt>
					<dd>Specify the dispersion angle of the speaker, in degrees.</dd>
				</dl>
			
		</dd>

		<dt><span class=cmdDialog>Overlap Options</span></dt>
		<dd>
			Speakers will be placed such that their sound fields will overlap by a specified amount,
			at a specified height.
			These settings are specified here.

				<dl>
					<dt>Overlap Mode</dt>
					<dd>
						
							<dl>
								<dt><span class=cmdDialog>Edge-Center</span></dt>
								<dd>The circles will overlap such that the edge of one circle is touching the center of the circle next to it.</dd>

								<dt><span class=cmdDialog>30% Fill</span></dt>
								<dd>The circles overlap by ~30%(?).
								Does not currently function properly.</dd>

								<dt><span class=cmdDialog>Edge-Edge</span></dt>
								<dd>The circles just touch at the edges.</dd>
							</dl>
						
					</dd>

					<dt>Overlap Height</dt>
					<dd>
						
							<dl>
								<dt><span class=cmdDialog>Head Height</span></dt>
								<dd>The calculated overlap will occur at the supplied head height.</dd>

								<dt><span class=cmdDialog>Floor</span></dt>
								<dd>The calculated overlap will occur at the floor.</dd>
							</dl>
						
					</dd>
				</dl>
			
		</dd>


		<dt><span class=cmdDialog>Drawing Options</span></dt>
		<dd>Regardless of what overlap options are set,
		You have the option of drawing coverage circles at Head Height and Floor.
		Check the box for each circle you want drawn.</dd>


		<dt><span class=cmdDialog>Placement Options</span></dt>
		<dd>
			Specify the way in which speakers will be placed.
				<dl>
					<dt><span class=cmdDialog>Array Mode</span></dt>
					<dd>
						
							<dl>
								<dt><span class=cmdDialog>Simple</span></dt>
								<dd>Will create an array of the size specified in <span class=cmdDialog>Array Size</span>,
								and the spacing will be decided by the <span class=cmdDialog>Speaker Properties</span>.</dd>

								<dt><span class=cmdDialog>SmartFill</span></dt>
								<dd>You will select a closed polyline in ModelSpace,
								which represents the boundary of a room or space,
								and based upon the settings in <span class=cmdDialog>Speaker Properties</span>,
								a speaker grid will be calculated and placed within the polyline.</dd>
								<dd><span class=cmdDialog>Array Size</span> settings are ignored in this mode.</dd>

								<dt><span class=cmdDialog>StupidFill</span></dt>
								<dd>You will select a closed polyline in ModelSpace,
								which represents the boundary of a room or space,
								and based upon the settings in <span class=cmdDialog>ArraySize</span>,
								a speaker grid will be calculated and placed within the polyline.</dd>
								<dd><span class=cmdDialog>Speaker Properties</span> are ignored in this mode for grid placement,
								but are still used for drawing speaker coverage.</dd>

								<dt><span class=cmdDialogButton>?</span></dt>
								<dd>Opens a help dialog with short explanations for each of the array modes.</dd>

							</dl>
						
					</dd>

					<dt><span class=cmdDialog>Array Size</span></dt>
					<dd>In "Simple" and "StupidFill" modes,
					you specify the desired array size in the <span class=cmdDialog>Rows:</span> and <span class=cmdDialog>Columns:</span> fields.
					</dd>

					<dt><span class=cmdDialog>Array Base Point</span></dt>
					<dd>in "Simple" mode, the array will be be placed from a single point.
					This point represents either a corner, or the center,
					of the bounding box of the calculated coverage.
						
							- <span class=cmdDialog>TL</span> - Top-Left corner
							- <span class=cmdDialog>TR</span> - Top-Right corner
							- <span class=cmdDialog>MC</span> - Middle-center
							- <span class=cmdDialog>BL</span> - Bottom-Left corner
							- <span class=cmdDialog>BR</span> - Bottom-Right corner
						
					</dd>

					<dt><span class=cmdDialog>Scale:...</span></dt>
					<dd>Specify the insertion scale for the placed speaker blocks.</dd>
				</dl>
			
		</dd>

		<dt><span class=cmdDialogButton>OK</span></dt>
		<dd>Accept the current settings in the dialog,
		and proceed to speaker array placement.</dd>

		<dt><span class=cmdDialogButton>Cancel</span></dt>
		<dd>Exit the dialog, and place no speakers.</dd>
	</dl>



## Place the speaker grid in modelspace
Upon clicking <span class=cmdDialogButton>OK</span> on the Speaker Planner dialog,
you will be tasked with placing the speaker grid into modelspace.
The specific procedure depends on the Array Mode:

<dl>
	<dt>Simple</dt>
	<dd>Select a point.  This point represents the point on the bounding rectangle,
	as specified in <span class=cmdDialog>Array Base Point</span>.</dd>

	<dt>SmartFill or StupidFill</dt>
	<dd>Select a closed polyline.<dd>
</dl>

The specified speakers will be created in a grid,
along with the desired coverage circles.
The newly placed speaker blocks will have an ID of "#",
ready to be labelled.



## Things you probably want to do to the speakers

	
		- Label the speakers
		- Link the speakers to each other
	


---

# SuperAlign Command


# SuperAlign
`= this.blurb `



More documentation of the SuperAlign Command


---

# SwapGear Command


# SwapGear
Replace one or all of a functional block with another

---
## Use
While working in a functional drawing, you may want to replace a given piece of functional gear.
SwapGear allows you to replace one or all of a selected component with another functional component.


---
## Procedure
- Select the gear to be swapped
- Select the gear to use in it's place
- Decide what to do with the other instances
			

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
	See MakeGear for more info.

<span class=cmdDialog>Manufacturer</span>
	Select the component's manufacturer from this list.

<span class=cmdDialog>Model</span>
	Select the component's model from this list.

<span class=cmdDialogButton>Make Gear</span>
	In the PutGear command, it is possible to switch to the MakeGear command by clicking this button.
	This option has been disabled when running SwapGear.

<span class=cmdDialogButton>Put Gear</span>
	Accept the currently selected component, and proceed to the replacement stage.

<span class=cmdDialogButton>Cancel</span>
	Exit from the SwapGear command without replacing any components.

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
	Exit from the SwapGear command without replacing any components.


---

# SwapPlot Command


# SwapPlot
Swap the plot state of a selection of layers



{{helpNode(
	header:## Use|
	contents:
		It may be useful to be able to toggle a selected object's layer's plot setting.
)}}



{{helpNode(
	header:## Procedure|
	contents:
		<span class=cmdPrompt>Select objects whose layer you want to toggle the plot for:</span>
		<span class=cmdPrompt>Select objects:</span> - Select the object(s) whose layer's plot setting you would like toggled.  
		If there is an active selection at the start of this command,
		that selection will be used instead of asking the user for a new selection.
		
		Regardless of how the selection is obtained, each selected object's layer's plot setting will be toggled.
		
		
		Tangentially similar to the commands NoPlot & DoPlot
)}}


---

# TabNameFix Command


# TabNameFix
Make the current Tab name the same as the drawing name



{{helpNode(
	header:## Use|
	contents:
		A layout tab's name should match the drawing name on the titleblock on that layout.
)}}


{{helpNode(
	header:## Procedure|
	contents:
		Instantly makes the current layout tab name match the drawing number in the titleblock on the current layout.
		Similar, but kinda opposite to DNameFix.
		![[DrawingNumberOnTitleBlock.png|FloatLeft]]
		![[DrawingNumberOnLayoutTab.png|FloatRight]]
)}}


---

# TDCalc Command


# TDCalc
Perform a throw-distance calculation to place a reasonably sized display for the specific requirements of a room



It can be helpful, during the planning phase, to have some idea of the capabilities of a specific-sized screen,
or to know how large of a screen will be required in a given situation.
<a href="http://proavschool.com/display-viewing-calculations-101/">Infocomm</a> has developed some standards which can assist during the selection of displays.
These standards have been built into TDCalc.

## The TDCalc dialog
![[TDCalcDialog.png|FloatRight]]

	<dl>
		<dt><span class=cmdDialog>Mode</span></dt>
		<dd>Select between the following:
			<dl>
				<dt>Known screen size</dt>
				<dd>You know how big the screen will be, you want to see who will be able to see it.</dd>

				<dt>Known distance</dt>
				<dd>You know the size of the room, or the viewing distance, you want to know the size of screen that would work.</dd>
			</dl>
		</dd>

		<dt><span class=cmdDialog>Type</span></dt>
		<dd>Select between the following:
			
				LCD
				Projection
			
			The calculations are the same, but the projection screen has a significantly narrower viewing cone.
		</dd>

		<dt><span class=cmdDialog>Detail Mode</span></dt>
		<dd>
			
				- Digital Signage - 8
				- Standard - 6
				- High Detail - 4
			
			Select a detail mode.  This essentially specifies how the screen is being used and what for.
			A higher number will mean that it will use larger images, and should be visible from farther away.
			It doesn't matter what's selected here, all 3 viewcones get created later anyway.
		</dd>

		<dt><span class=cmdDialog>Aspect Ratio</span></dt>
		<dd>Select an aspect ratio:
			
				- 16:9
				- 16:10
			
		</dd>

		<dt><span class=cmdDialog>Plan Units</span></dt>
		{{devNote(text:This should be tied into SetDrawingScaleType to automatically know the required scale.|floatside:right)}}
		<dd>Select what units the plan drawing is using:
			
				- MM - Metric
				- INCHES - Imperial
			
		</dd>

		<dt><span class=cmdDialogButton>OK</span></dt>
		<dd>Accept the current settings, proceed to the drawing stage.</dd>
		
		<dt><span class=cmdDialogButton>Cancel</span></dt>
		<dd>Exit the command, do not create any throw-distance calculations.</dd>
	</dl>



## Procedure - Known screen size
![[TDCalcScreenSizeDialog.png|FloatRight]]
If you are in "Known screen size" mode, you will need to supply a diagonal dimension for the screen:
	<dl>
		<dt><span class=cmdDialog>Specify the diagonal of the screen (Inches):</span></dt>
		<dd>Specify the desired diagonal of the screen.
		This value must be supplied in inches, regardless of plan units.</dd>

		<dt><span class=cmdPrompt>Specify the screen location (center):</span></dt>
		<dd>Specify the center of the front surface of the screen.</dd>

		<dt><span class=cmdPrompt>Point toward viewer:</span></dt>
		<dd>Specify the direction toward the viewer.</dd>
	</dl>



## Procedure - Known distance
If you are in "Known distance" mode, you will simply supply that distance:
	<dl>
		<dt><span class=cmdPrompt>Specify the screen location (center):</span></dt>
		<dd>Specify the center of the front surface of the screen.</dd>

		<dt><span class=cmdPrompt>Specify the distance to the viewer (and angle):</span></dt>
		<dd>Specify the direction toward the viewer and the distance to the furthest viewer.</dd>
	</dl>



## Procedure - Drawing
![[TDCalcResults.png|FloatRight]]
Once both points have been selected, the screen, it's diagonal (as text),
and the 3 separate view-cones will all be created.


The viewcones will be created on the following layers:

	- "AVG_Plan_Sightlines_Detailed"
	- "AVG_Plan_Sightlines_Standard"
	- "AVG_Plan_Sightlines_Digital Signage"

These represent the ideal viewing areas for each detail level.


---

# TermStrip Command


# TermStrip
Create a terminal strip block




![[TermStrip.png|FloatRight]]
<span class=cmdPrompt>Specify the starting point or [Edit]:</span> Specify the input side of the first terminal in the strip.
<span class=cmdPrompt>How many terminals?</span> Provide an integer, representing the total number of terminals you would like on this strip.
The terminal strip block will be created where placed by the user.  The block will be named "AVG_TERMSTRIP_#" where # is the number of terminals.
<span class=cmdPrompt>Edit</span> Select an existing terminal strip block, and specify a new number of terminals.  A new termstrip block will be created, and the selected termstrip block will be replaced.
The terminal strip block is created with an attribute above the top of the block, allowing the user to apply a label.

## Terminal strip trivia

- The head of each screw is turned a random amount during block creation.


---

# ThawAll Command


# ThawAll
Thaw all layers



{{helpNode(
	header:## Use|
	contents:
		It may be useful to thaw all layers in a drawing.
)}}


{{helpNode(
	header:## Procedure|
	contents:
		Immediately thaws all layers in the drawing.
		Opposite of the command FreezeAll
)}}


---

# UnLockAll Command


# UnLockAll
Unlock all layers



{{helpNode(
	header:## Use|
	contents:
		It may be useful to unlock all layers in a drawing.
)}}


{{helpNode(
	header:## Procedure|
	contents:
		Immediately unlocks all layers in the drawing.
		Opposite of the command LockAll
)}}


---

# UpdateAllPlanRoomBlocks Command


# UpdateAllPlanRoomBlocks
`= this.blurb `



More documentation of the UpdateAllPlanRoomBlocks Command


---

# UpdateAssetTags Command


# UpdateAssetTags
`= this.blurb `

## Use
Each piece of Equipment in a functional drawing will be scanned for information during GearLister operations. Part of that information is meant to be a unique identifier. Originally this was the CAD handle of the entity. This was guaranteed to be unique in the drawing, and worked just great.

But when we run GearLister, it outputs that handle, and the programmers cannot identify what things on the drawing from handles, they don't have access to that.

UpdateAssetTags puts a unique identifier next to each piece of equipment which is plottable, so that other items on the drawings can be related to items on a gearlist.

## Procedure
Run the UpdateAssetTags command, and all of the equipment in the current drawing will have its AssetTag attribute updated to reflect the CAD handle of the entity.

---

# UpdateConduitLabels Command


# UpdateConduitLabels
Update conduit labels to match DevManager definitions ^2245b6



{{note(text:This command requires that this drawing be part of a DeviceManager project.)}}
![[ConduitFill-Results.png|FloatRight]]
## Procedure
Select conduit labels created with ConduitFillFromDev,
and press <span class=keyboardKey>Enter</span>, and all selected label blocks will be re-created to reflect changes made in DeviceManager.

## Things you probably want to do with the conduit labels

	- Change the conduit label settings, to change the label contents.


---

# UpdateDevices Command


# UpdateDevices
Update devices to match the definitions in DeviceManager ^92cc5e



{{note(text:This command requires that this drawing be part of a DeviceManager project.)}}
## Procedure
Select device blocks created with PutDevice,
and press <span class=keyboardKey>Enter</span>, and all selected device blocks will be re-created to reflect changes made in DeviceManager.


## Things you probably want to do to the devices

	
		- Change individual device settings.
		- Link some device blocks.
		- Dump a list of devices from the current drawing, using one of the following:
		
			- DeviceLister.
			- DeviceListerSorted.
			- DeviceListerFromFunc.
		
		- Device blocks are also used in the following functional drawing export tools:
		
			- CableLister
			- CableLister2
			- CablePullSchedule
			- GearLister
		
	


---

# UpdateLegends Command


# UpdateLegends
Update in-place or create and insert the standard tables ^b63c41



{{note(text:This command requires that this drawing be part of a DeviceManager project.)}}
Thanks to the large quantity of information stored with the DeviceManager definitions,
the creation of various legends has been greatly simplified.

This command will automatically update the following legends based upon the settings for every device in the DeviceManager definition.

	- Device legend
	- Cable type schedule
	- Power & Comm symbols legend



![[BigDevTable.png|Full]]
![[CableTable.png|Full]]
![[PowerTable.png|Full]]


{{note(text:The power & comm symbols legend's footnotes can be overridden.)}}


---

# UpdateLogo Command


# UpdateLogo




{{helpNode(header:## Use|
	contents:
		UpdateLogo updates all instances of the old logo to the new logo.
)}}

{{helpNode(header:## Procedure|
	contents:
		Run UpdateLogo, and all instances of the logo will be immediately updated to the new logo.
		If the old logo block is still referenced somewhere in the drawing, you will be alerted to that fact here.
)}}


---

# UpdatePowerAndCommGeometry Command


# UpdatePowerAndCommGeometry
`= this.blurb `



More documentation of the UpdatePowerAndCommGeometry Command


---

# UpgradeEquipmentAttributes Command


# UpgradeEquipmentAttributes
`= this.blurb `


## Use 
This command will be updated as needed, so it will likely have more than one use, or purpose. 

### February 2024
It was decided that the attributes on the functional blocks had become stale. We rarely, if ever, put IP addresses into blocks, so why would we have a reserved IP attribute. The same is roughly true of the ID attribute, which was, I believe, originally for things like touchpanels.
Perhaps it made more sense on only some blocks, like touchpanels, cresnet devices, etc.

But I was finding that people were using those attributes for things that weren't either of those properties, and that a more general-use notes attribute would be more useful. So I updated MakeGear to create only a single multi-line Notes attribute. 

UpgradeEquipmentAttributes updates equipment in the current drawing




---

# UpgradeEquipmentAttributesGlobal Command


# UpgradeEquipmentAttributesGlobal
`= this.blurb `



More documentation of the UpgradeEquipmentAttributesGlobal Command


---

# VLXCopy Command


# VLXCopy
`= this.blurb `



More documentation of the VLXCopy Command


---

# VLXRevert Command


# VLXRevert
`= this.blurb `



More documentation of the VLXRevert Command


---

# WallWart Command


# WallWart
Create a wallwart block with some text in it



![[WallWartDialog1.png|FloatRight]]
Create a wallwart block for placement in a functional drawing.
The wallwart block can go in either direction, the user must specify this at creation time.

![[WallWartDialog2.png|FloatRight]]
The wallwart contains a multi-line attribute, whose contents can be set from the dialog which appears at creation time.

![[SingleCableWallwart.png|FloatRight]]
The wallwart block is inserted partway up the side, as shown in the image to the right.
The wallwart block is placed on the layer "AVG_Equipment".
This can also be accomplished using the wallwart option in SingleCable.


---

# Watermark Command


# Watermark
Apply watermarks to selected layouts in the current drawing







		
		
{{helpNode(header:## Use|
	contents:
		![[Watermark-Results.png|FloatRight]]
		It may be desirable to mark drawings with a watermark across the page. 
		Watermark allows you to quickly manage watermarks across all layouts in the current drawing.
)}}

{{helpNode(
	header:## Procedure|
	contents:
		The watermark command takes place entirely within some dialogs.  You will:
			
				- Select the layouts to which you would like to add a watermark in the {{headerLink(text:main watermark dialog|id:mainwatermarkdlg)}}
				- Edit the contents of the watermark in the {{headerLink(text:watermark editor dialog|id:watermarkeditor)}}
			
		
		
		{{helpNode(
			header:### The main watermark dialog|
			id:mainwatermarkdlg|
			contents:
				![[Watermark-MainDialog.png|FloatRight]]
				This dialog displays a list of all paperspace layouts found within the current drawing, 
				along with any watermark that appears on that sheet.
				
				{{helpNode(
					header:<span class=cmdDialog>Select</span>|
					contents:
						{{helpNode(
							header:<span class=cmdDialogButton>All</span>|
							contents:Select all sheets in the sheet list.
						)}}
						
						{{helpNode(
							header:<span class=cmdDialogButton>Invert</span>|
							contents:Invert the current selection.  
							All sheets that are selected will no longer be selected.
							All sheets that are not selected will now be selected.
						)}}
						
						{{helpNode(
							header:<span class=cmdDialogButton>None</span>|
							contents:Clear the sheet selection so none are selected.
						)}}
				)}}
				
				{{helpNode(
					header:<span class=cmdDialog>Sheet</span>|
					contents:Displays the list of each sheet in the current drawing, along with any watermark that appears on that sheet.
							Sheets may be selected directly from this list.
				)}}
				
				{{helpNode(
					header:<span class=cmdDialogButton>Edit</span>|
					contents:Edit the currently selected sheets' watermark, in the {{headerLink(text:watermark editor dialog|id:watermarkeditor)}}.
				)}}
				
				{{helpNode(
					header:<span class=cmdDialogButton>Clear</span>|
					contents:Remove the watermarks from the currently selected sheets.
				)}}
				
				{{helpNode(
					header:<span class=cmdDialogButton>OK</span>|
					contents:Accept changes to the watermarks, close the dialog, and create the watermarks for each sheet, as specified.
				)}}
				
				{{helpNode(
					header:<span class=cmdDialogButton>Cancel</span>|
					contents:Discard any changes to the watermarks, close the dialog, don't make any changes to watermarks on sheets.
				)}}
		)}}
		
		{{helpNode(
			header:### The watermark editor dialog|
			id:watermarkeditor|
			contents:
				![[Watermark-EditDialog.png|FloatRight]]
				This dialog will be displayed when editing watermarks.  
				Provide text in the edit box, and press <span class=cmdDialogButton>OK</span> to apply the watermark to the previously selected sheets.
				Pressing <span class=cmdDialogButton>Cancel</span> will discard any change, and return you to the {{headerLink(text:main watermark dialog|id:mainwatermarkdlg)}}.
				
		)}}
}}


---

# WBlockBatch Command


# WBlockBatch





---

# Weld Command


# Weld
Create a welding symbol

---
## Procedure
- #Define some Weld properties in the weld dialog
- #Draw a leader and place the weld symbol in space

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
All weld properties may be changed using ChangeWeld


---

# WhiteBackground Command


# WhiteBackground
Make the background of AutoCAD white

---
## Related Commands
```dataview
TABLE WITHOUT ID
	link(file.link, commandName) AS " ", blurb as ""
FROM "AutoCAD Command Reference"
WHERE contains(categories, this.categories[0]) AND commandName != this.commandName
```


---

# WRev Command


# WRev
Aligned Vision Group Revision - Set or create a new rev layer, use it to create rev clouds about things.



{{note(text:SetDrawingScaleType will be automatically run if needed at the start of the command.)}}
![[WRev-Results.png|FloatRight]]
Creates a revision cloud on a numbered revision layer,
and places a revision note block in the top-right corner of the revision cloud.
Revisions can be combined.

![[SetRevLayer-Dialog.png|FloatRight]]
Upon first running, the revision layer will be set, but can be changed using the command SetRevLayer.


---

# WriteBlockBatch Command


# WriteBlockBatch
`= this.blurb `



More documentation of the WriteBlockBatch Command


---

# XDevices Command


# XDevices
Adds an X to the end of the ID attribute



![[XDevices-Result.png|FloatRight]]
Select any device blocks you would like to mark,
and press <span class=keyboardKey>Enter</span>, and the blocks' IDs will have an X appended to them.


---

# XMark Command


# XMark
`= this.blurb `



More documentation of the XMark Command


---

# XRefCleaner Command


# XRefCleaner
Clean an xref, either this one or a bunch



{{helpNode(
	header:## Use|
	contents:
		Architectural backgrounds for floorplan drawings will come from a variety of sources.
		It is impossible for us to have control over those source's drawing standards,
		so backgrounds will be drawn in different ways.
		In order to standardize the look of architectural backgrounds, they must be cleaned.
)}}

{{helpNode(
	header:## Procedure|
	contents:
		
			
				- Specify the drawing mode in the {{headerLink(text:XREF Cleaner dialog|id:xrefclndlg)}}.
				- Select the specific XRef files in the {{headerLink(text:XREF File Selection dialog|id:xreffiledlg)}}.
				- Take a short break while XRefCleaner chugs away.
			
		

		{{helpNode(
			header:### The XREF Cleaner dialog|
			id:xrefclndlg|
			contents:
				![[XRefCleaner-Dialog-Start.png|FloatRight]]
				Background drawings can be cleaned in 1 of 2 ways:
					{{helpNode(
						header:<span class=cmdDialogButton>This drawing is an XREF</span>|
						contents:Click this if you are running from within the background file.
					)}}

					{{helpNode(
						header:<span class=cmdDialogButton>This drawing contains XREFs</span>|
						contents:Click this if you are running from within your floorplan drawing, where a background is inserted as an XREF.
					)}}
		)}}

		{{helpNode(
			header:### The XREF File Selection dialog|
			id:xreffiledlg|
			contents:
				![[XRefCleaner-Dialog-FileSelect.png|FloatRight]]
				If you selected <span class=cmdDialogButton>This drawing contains XREFs</span>,
				the drawing will be scanned, and any inserted XREFs will be listed in a dialog.
				Any drawings checked in this dialog will be processed individually.

				{{helpNode(
					header:<span class=cmdDialogButton>OK</span>|
					contents:Proceed to process the checked drawing files.
				)}}

				{{helpNode(
					header:<span class=cmdDialogButton>Cancel</span>|
					contents:Cancel the command, don't process any XREFs.
				)}}

				{{helpNode(
					header:<span class=cmdDialogButton>Select All</span>|
					contents:Check all of the drawings in the list box.
				)}}

				{{helpNode(
					header:<span class=cmdDialogButton>Clear All</span>|
					contents:Uncheck all of the drawings in the list box.
				)}}
		)}}

		
		Regardless of the method used, the end-goal is still the same:  Get everything to look grey.
		In order to accomplish that goal, the following changes will be made in each drawing file:
			
				- Set each layer's colour to 252.
				- Set each object's lineweight to "ByLayer".
				- Set each object's colour to "ByLayer".
				- Remove any colour overrides from Text, MText, or Dimension objects.
				- Remove any colour overrides from Dimension styles.
			
		
)}}


---

# Zero Command


# Zero
Thaw, Turn on, Unlock, and set current layer \"0\"



Sets the current layer to the layer "0".
Unlike the commands 1 - 8, Zero does not affect the current selection.


---

# manuscript

