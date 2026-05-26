---
type: AutoCADCommand
commandName: MakePanel
blurb: Create a functional panel block
aliases:
  - MakePanel
tags:
  - AutoCADCommand
  - unreviewed
cmdAliases: 
categories:
  - Panel
dwgtypes:
  - "[[AV-300 - Functional]]"
---
# MakePanel
Create a functional panel block



[[MakePanel Command|MakePanel]] creates blocks for use in functional drawings which represent audio/video/control components.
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
- <span class=cmdDialogButton>Cancel</span> - Completely end the [[MakePanel Command|MakePanel]] command.




## Naming Conflicts
![[MakePanelFileConflict.png|FloatRight]]
The supplied block name must be unique in the current drawing.
If you provide the name of a block which already exists in the current drawing, you will be alerted to this fact.
You must provide a unique name.


Upon completing the process of naming the panel block, you will now be tasked with selecting a location for the block, and then defining the connectors.

## Block Creation
<span class=cmdPrompt>Specify a starting point for the gear:</span> You are selecting the location for the middle of the left end of the first input connector.
<span class=cmdPrompt>Specify direction [Input/Output]<Input></span> Next, specify whether this is an input or output panel.
Unlike [[MakeGear Command|MakeGear]] blocks, panels only have connectors on one side.
<span class=cmdPrompt>-------------------------------------</span>
<span class=cmdPrompt>------Building input connectors------</span>
<span class=cmdPrompt>-------------------------------------</span>
<span class=cmdPrompt>Specify connector label or [Blank/Attribute/MUlti/Group/End/Undo]:</span> Specify a connector label.
This is the text that will go inside of the block, next to the connector.		
{{note(text:If you need to label a connector with "B" "A" "MU" "G" "E" or "U", provide the label between double quotes.  Otherwise, you will trigger the option.)}}
<span class=cmdPrompt>Specify connector type:</span> Specify the connector type.  This is the text that will go within the connector.
Use the prompts to define all connectors, then <span class=cmdPrompt>End</span> to end block creation.

{{note(text:Panel blocks only exist in the current drawing.  They are not and shouldn't be [[PushGear Command|pushed]].  Panel blocks can be copied between drawings, but there is potential for naming conflicts)}}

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
Unlike the card option in [[MakeGear Command|MakeGear]], you do not start and end groups,
you simply create headers for each section, and proceed to build the connectors as normal.
