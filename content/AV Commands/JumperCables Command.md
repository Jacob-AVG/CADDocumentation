---
type: AutoCADCommand
commandName: JumperCables
blurb: Create jumper cables, e.g. for amplifier inputs
aliases:
  - JumperCables
tags:
  - AutoCADCommand
cmdAliases:
  - JumpCables
  - JumpCabs
  - JumpCab
  - JC
categories:
  - Cable
dwgtypes:
  - "[[AV-300 - Functional]]"
---
# JumperCables
Create jumper cables, e.g. for amplifier inputs

## Use
![[Jumpers.png]]	Jumper cables can be drawn using [[SingleCable Command|SingleCable]] or [[MultiCable Command|MultiCable]] command but it's a little cludgy.  **JumperCables** makes jumper cables easy to draw.



## Procedure		

- [[#Select the cable type]]
- [[#Define the first jumper's start and end]]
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


**JumperCables** will now create some un-looped [[Functional Cable|cables]].
