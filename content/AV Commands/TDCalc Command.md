---
type: AutoCADCommand
commandName: TDCalc
blurb: Perform a throw-distance calculation to place a reasonably sized display for the specific requirements of a room
aliases:
  - TDCalc
tags:
  - AutoCADCommand
  - unreviewed
cmdAliases: 
categories:
  - Planning
dwgtypes:
  - "[[AV-100 - Floorplan]]"
---
# TDCalc
Perform a throw-distance calculation to place a reasonably sized display for the specific requirements of a room



It can be helpful, during the planning phase, to have some idea of the capabilities of a specific-sized screen,
or to know how large of a screen will be required in a given situation.
<a href="http://proavschool.com/display-viewing-calculations-101/">Infocomm</a> has developed some standards which can assist during the selection of displays.
These standards have been built into [[TDCalc Command|TDCalc]].

## The TDCalc dialog
![[TDCalcDialog.png|FloatRight]]

	<dl>
		<dt><span class=cmdDialog>Mode</span></dt>
		<dd>Select between the following:
			<dl>
				<dt>Known screen size</dt>
				<dd>You know how big the screen will be, you want to see who will be able to see it.</dd>

				<dt>Known distance</dt>
				<dd>You know the size of the room, or the viewing distance, you want to know the size of screen that would work.</dd>
			</dl>
		</dd>

		<dt><span class=cmdDialog>Type</span></dt>
		<dd>Select between the following:
			
				LCD
				Projection
			
			The calculations are the same, but the projection screen has a significantly narrower viewing cone.
		</dd>

		<dt><span class=cmdDialog>Detail Mode</span></dt>
		<dd>
			
				- Digital Signage - 8
				- Standard - 6
				- High Detail - 4
			
			Select a detail mode.  This essentially specifies how the screen is being used and what for.
			A higher number will mean that it will use larger images, and should be visible from farther away.
			It doesn't matter what's selected here, all 3 viewcones get created later anyway.
		</dd>

		<dt><span class=cmdDialog>Aspect Ratio</span></dt>
		<dd>Select an aspect ratio:
			
				- 16:9
				- 16:10
			
		</dd>

		<dt><span class=cmdDialog>Plan Units</span></dt>
		{{devNote(text:This should be tied into [[SetDrawingScaleType command|SetDrawingScaleType]] to automatically know the required scale.|floatside:right)}}
		<dd>Select what units the plan drawing is using:
			
				- MM - Metric
				- INCHES - Imperial
			
		</dd>

		<dt><span class=cmdDialogButton>OK</span></dt>
		<dd>Accept the current settings, proceed to the drawing stage.</dd>
		
		<dt><span class=cmdDialogButton>Cancel</span></dt>
		<dd>Exit the command, do not create any throw-distance calculations.</dd>
	</dl>



## Procedure - Known screen size
![[TDCalcScreenSizeDialog.png|FloatRight]]
If you are in "Known screen size" mode, you will need to supply a diagonal dimension for the screen:
	<dl>
		<dt><span class=cmdDialog>Specify the diagonal of the screen (Inches):</span></dt>
		<dd>Specify the desired diagonal of the screen.
		This value must be supplied in inches, regardless of plan units.</dd>

		<dt><span class=cmdPrompt>Specify the screen location (center):</span></dt>
		<dd>Specify the center of the front surface of the screen.</dd>

		<dt><span class=cmdPrompt>Point toward viewer:</span></dt>
		<dd>Specify the direction toward the viewer.</dd>
	</dl>



## Procedure - Known distance
If you are in "Known distance" mode, you will simply supply that distance:
	<dl>
		<dt><span class=cmdPrompt>Specify the screen location (center):</span></dt>
		<dd>Specify the center of the front surface of the screen.</dd>

		<dt><span class=cmdPrompt>Specify the distance to the viewer (and angle):</span></dt>
		<dd>Specify the direction toward the viewer and the distance to the furthest viewer.</dd>
	</dl>



## Procedure - Drawing
![[TDCalcResults.png|FloatRight]]
Once both points have been selected, the screen, it's diagonal (as text),
and the 3 separate view-cones will all be created.


The viewcones will be created on the following layers:

	- "AVG_Plan_Sightlines_Detailed"
	- "AVG_Plan_Sightlines_Standard"
	- "AVG_Plan_Sightlines_Digital Signage"

These represent the ideal viewing areas for each detail level.
