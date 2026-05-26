---
type: AutoCADCommand
commandName: PTDCalc
blurb: Perform a throw-distance calculation for a projector
aliases:
  - PTDCalc
tags:
  - AutoCADCommand
  - unreviewed
cmdAliases: 
categories:
  - Planning
  - Unfinished
dwgtypes:
  - "[[AV-100 - Floorplan]]"
---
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
