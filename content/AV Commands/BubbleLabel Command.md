---
type: AutoCADCommand
commandName: BubbleLabel
blurb: Create labels at bubbles
aliases:
  - BubbleLabel
tags:
  - AutoCADCommand
cmdAliases:
  - BubLab
categories:
  - Text
  - Bubbles
dwgtypes:
  - "[[AV-300 - Functional]]"
---
# BubbleLabel
Create labels at bubbles




## Use
It can be very helpful to label bubbles, 
indicating the destination of the cables traversing the bubble pair.
This label is not meant as an individual cable label, for that you should use [[SDLabels Command|SDLabels]].
This label is meant to refer to all the cables traversing the bubble pair.		

---
## Procedure
![[BubbleLabel.png|FloatRight]]

- [[#Select one or more bubbles]]
- [[#Select the side on which you'd like the label]]
- [[#Provide the label text]]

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
