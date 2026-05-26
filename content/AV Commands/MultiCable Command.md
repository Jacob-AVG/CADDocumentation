---
type: AutoCADCommand
commandName: MultiCable
blurb: Draw multiple cables at once
aliases:
  - MultiCable
tags:
  - AutoCADCommand
cmdAliases:
  - MC
categories:
  - Cable
dwgtypes:
  - "[[AV-300 - Functional]]"
---
# MultiCable
Draw multiple cables at once



![[CableTypePicker.png|FloatRight]]Draw multiple cables in a buss for a functional drawing.  You may also be looking for [[SingleCable Command|SingleCable]].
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
{{note(text:Bubbles require [[PutFrames Command|functional frames]])}}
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
#todo this should be in a separate file, but also merged with the same in [[SingleCable Command]]
SingleCable and MultiCable objects are simple polyline entities on an Aligned Vision Group cable layer.
Until they are labelled, or routed through a reference bubble, in which case, shit gets heavy.

- A cables which is labelled will have an association with the label block objects which were created.  This allows other tools to know which labels belong to which cables.
- Each half of a cable which is routed through a reference bubble will have an association with each other, as well as the bubble.  This allows other tools to know which cables are paired together.

Because of these reasons, there are a number of things to keep in mind while working with cables:

- Never copy a cable which has been labelled.  This will cause duplicate associations, and unpredictable behaviour when trying to label the new, "unlabelled" cables.  Use [[FuncCopy Command|FuncCopy]] instead.
- Never copy a cable which goes through a bubble.  Even if you copy both ends, it's still asking for trouble.  Use [[FuncCopy Command|FuncCopy]] instead.
- Never delete one end of a cable that goes through a bubble.  This creates a "broken cable", as the leftover cable has a reference to a deleted object.  Delete both cables at once.
- Never attempt to change the bubble through which a cable is routed.


---
## Things you probably want to do to the cables

- [[LOOP Command|LOOP]] / [[DeLoop Command|DeLoop]].
- [[Labels Command|Apply labels]].
- [[FindBrokenCables Command|Find]] or [[FixBrokenCable Command|fix]] broken cables.
- [[FindUnlabeledCables Command|Find unlabelled cables]].


---
## Multi-Cable Trivia

- If only one output is selected, Multicable is just a different kind of [[SingleCable Command|SingleCable]]
- If you select an input, and use <span class=cmdPrompt>Multi</span>, press <span class=keyboardKey>Enter</span>, then select the next connector down,
<span class=cmdPrompt>Multi</span> again, and stretch out straight, you've basically created [[JumperCables Command|JumperCables]].
