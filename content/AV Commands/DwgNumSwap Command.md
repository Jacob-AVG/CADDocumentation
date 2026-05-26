---
type: AutoCADCommand
commandName: DwgNumSwap
blurb: Swap Dwg numbers in a functional drawing.  Change numbers in funcframes, bubbles, layout names
aliases: [DwgNumSwap]
tags: [AutoCADCommand,unreviewed]
cmdAliases:
categories: [Layout, Cleanup]
dwgtypes: 
  - "[[Any Drawing]]"
---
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
				- [[PutFrames command|Functional frames]]
				- [[Bubbler command|Bubbles]]
			
		</dd>
	</dl>
