---
type: AutoCADCommand
commandName: MakeGear
blurb: Create functional gear block
aliases:
  - MakeGear
tags:
  - AutoCADCommand
  - unreviewed
cmdAliases:
  - MG
categories:
  - Gear
dwgtypes:
  - "[[AV-300 - Functional]]"
---
# MakeGear
Create functional gear block



[[MakeGear Command|MakeGear]] creates blocks for use in functional drawings which represent audio/video/control components.
## Naming Dialog
![[MakePartInFunctional.png]]

- Type - Select what type of block you are creating.  Select from the following:	
	- Functional - Anything connected.  You will define full connector complement for the block.
	- Accessory - Additional items to the system.  You will only define a header.  Accessories do not plot, but are captured by [[GearLister Command|GearLister]].	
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
- <span class=cmdDialogButton>Cancel</span> - Completely end the [[MakeGear Command|MakeGear]] command.
- <span class=cmdDialogButton>Make CardFrame</span> - Launches the command [[MakeCardFrame Command|MakeCardFrame]].



---
## Naming Conflicts
![[MakeGearFileConflict.png]]
The Manufacturer and Model will be combined to create the block name - "MANUFACTURER ~ MODEL". Illegal characters will be replaced in order to generate the file and block names.
This block will be stored in the folder "...\\Engineering Cad Standards\\Blocks\\Functionals\\MANUFACTURER\\".
If there is already a block by that name, or if there is an accessory stored by that name,
the block conflict dialog will be displayed.



- <span class=cmdDialogButton>Choose new info</span> will send you back to the block naming dialog to supply new info.
- <span class=cmdDialogButton>Redefine</span> will allow you to create the block, and will push the block to the library, overwriting the existing block definition.  This will NOT overwrite existing blocks in other drawings, that's not how blocks work.
- <span class=cmdDialogButton>Cancel</span> will completely end the [[MakeGear Command|MakeGear]] command.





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
The block now exists in the library, and can be placed using [[PutGear Command|PutGear]].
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

- [[PutGear Command|Put]] the gear into a functional drawing.
- [[FlipGear Command|Flip]] the gear horizontally, to swap inputs and outputs.
- Create a [[CloneGear Command|clone]] of the gear.
- [[PushGear Command|Push]] the gear back to the library, after making changes to the block.
- Compile a [[GearLister Command|list]] of selected gear.


