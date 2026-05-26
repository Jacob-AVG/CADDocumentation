---
type: AutoCADCommand
commandName: PutFrame
blurb: Place a layout frame in modelspace
aliases:
  - PutFrame
tags:
  - AutoCADCommand
  - unreviewed
cmdAliases: 
categories:
  - Layout
  - Alignment
  - DataDump
dwgtypes:
  - "[[AV-300 - Functional]]"
  - "[[AV-400 - Rack]]"
  - "[[AV-500 - Panel]]"
  - "[[AV-600 - Detail]]"
---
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
	
		- [[MakeLayoutFromLayoutFrames command|MakeLayoutFromLayoutFrames]]
		- [[PushFrameInfoToLayout Command|PushFrameInfoToLayout]]
		- [[GetInfoForLayout Command|GetInfoForLayout]]
		- [[MissingLayouts Command|MissingLayouts]]
		- [[Bubbler Command|Bubbler]]
		- The bubble option in [[SingleCable Command|single]] or [[MultiCable Command|multi]] cables.
		- [[DwgNumSwap Command|DwgNumSwap]]
	



This is a much simpler and worse version of the command [[PutFrames Command|PutFrames]].
{{devNote(text:This command should probably die)}}
