---
type: AutoCADCommand
commandName: SingleCable
blurb: Draw a single cable
aliases:
  - SingleCable
tags:
  - AutoCADCommand
cmdAliases:
  - CX
categories:
  - Cable
dwgtypes:
  - "[[AV-300 - Functional]]"
---
# SingleCable
Draw a single cable
![[CableTypePicker.png|FloatRight]]Draw a single cable for a functional drawing.  You may also be looking for [[MultiCable Command|MultiCable]].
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
Once Spline mode has been selected, it cannot be turned off for the current cable.  Spline cables are not allowed to traverse [[Drawing Traversal Bubble|bubbles]].


---
## Cable Terminators
There are a number of block objects which can be placed onto the ends of the cables at creation time.

### Arrows
![[CArrow.png|FloatRight]]
<span class=cmdPrompt>Arrow</span> creates an arrow at the start or end of a cable.
The arrow block is placed on the same layer as the cable.
Upon placing the arrow, allows the user to specify a note next to the arrow as MText.
This can also be accomplished using the command [[CArrow Command|CArrow]].
Usually represents the cable coming from other trades, such as "Telco by others".
<span class=cmdPrompt>Arrow</span>is an available option on all cable types.

### Spare
![[CSpare.png|FloatRight]]<span class=cmdPrompt>sPare</span> creates a spare symbol at the start or end of a cable.
The spare block is placed on the same layer as the cable.
This can also be accomplished using the command [[CSpare Command|CSpare]].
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
This can also be accomplished using the command [[WallWart Command|WallWart]].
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
>Bubbles require [[PutFrames Command|functional frames]]

Existing functional reference [[Bubbler Command|bubbles]] can be traversed with [[SingleCable Command|SingleCable]] objects.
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
[[Functional Cable|Cable]] objects are simple polyline entities on an Aligned Vision Group cable layer.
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
