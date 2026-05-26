---
type: AutoCADCommand
commandName: NoteBox
blurb: Draw a NoteBox Around Stuff
aliases:
  - NoteBox
tags:
  - AutoCADCommand
cmdAliases: 
categories: 
dwgtypes:
  - "[[Any Drawing]]"
---
# NoteBox
`= this.blurb `

Similar to [[AlertBox Command|AlertBox]], but on a non-plotting layer

![[NBox-Results.png|FloatRight]]
It is often useful to be able to make notes for yourself or others in the drawing.
These notes often involve many objects in the drawing,
so it is helpful to be able to draw a box around those objects.


The **NBox** command will ask you to draw a rectangle,
and then ask for a label for the note box.
The box and text will be created on the non-plot notes layer.
The text height and width of the polyline will be set based upon the height of the drawn rectangle,
so the relative sizes are always reasonably appropriate.
