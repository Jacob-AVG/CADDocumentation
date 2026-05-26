---
type: AutoCADCommand
commandName: SpkrPlanOld
blurb: Perform a speaker coverage calculation of an area as selected by the user, draw speakers and coverage circles
aliases:
  - SpkrPlanOld
tags:
  - AutoCADCommand
  - unreviewed
cmdAliases: 
categories:
  - Planning
  - Old
dwgtypes:
  - "[[AV-100 - Floorplan]]"
---
# SpkrPlanOld
Perform a speaker coverage calculation of an area as selected by the user, draw speakers and coverage circles



Placing speakers in a plan drawing can be a pain in the butt.
[[SpkrPlanOld Command|SpkrPlanOld]]'s purpose is to simplify the process of specifying and creating a grid of speakers.


{{note(text:This command creates bad scaling in most situations.
It can be fixed manually, but you should probably just use the slightly better version,
[[SpkrPlan Command|SpkrPlan]])}}

## Procedure

	
		- Specify Speaker Plan settings in the Speaker Planner dialog
		- Place the speaker grid in modelspace
	


## The Speaker Planner dialog
![[SpkrPlan-Dialog.png|FloatRight]]

	<dl>
		<dt><span class=cmdDialog>Speaker Properties</span></dt>
		<dd>
			Select the speaker properties
				<dl>
					<dt><span class=cmdDialog>Device Type:</span></dt>
					<dd>This is just a text field on the actual SpkrPlanOld dialog.
					Specify a value for the TAG attribute in the placed speakers.</dd>
					
					<dt><span class=cmdDialog>Ceiling Height:</span></dt>
					<dd>Specify the height at which the speakers are to be mounted,
					in the units of the current drawing.</dd>

					<dt><span class=cmdDialog>Head Height:</span></dt>
					<dd>Specify a reasonable head height,
					in the units of the current drawing.
					This value is used later for figuring out overlaps.</dd>

					<dt><span class=cmdDialog>Dispersion Angle:</span></dt>
					<dd>Specify the dispersion angle of the speaker, in degrees.</dd>
				</dl>
			
		</dd>

		<dt><span class=cmdDialog>Overlap Options</span></dt>
		<dd>
			Speakers will be placed such that their sound fields will overlap by a specified amount,
			at a specified height.
			These settings are specified here.

				<dl>
					<dt>Overlap Mode</dt>
					<dd>
						
							<dl>
								<dt><span class=cmdDialog>Edge-Center</span></dt>
								<dd>The circles will overlap such that the edge of one circle is touching the center of the circle next to it.</dd>

								<dt><span class=cmdDialog>30% Fill</span></dt>
								<dd>The circles overlap by ~30%(?).
								Does not currently function properly.</dd>

								<dt><span class=cmdDialog>Edge-Edge</span></dt>
								<dd>The circles just touch at the edges.</dd>
							</dl>
						
					</dd>

					<dt>Overlap Height</dt>
					<dd>
						
							<dl>
								<dt><span class=cmdDialog>Head Height</span></dt>
								<dd>The calculated overlap will occur at the supplied head height.</dd>

								<dt><span class=cmdDialog>Floor</span></dt>
								<dd>The calculated overlap will occur at the floor.</dd>
							</dl>
						
					</dd>
				</dl>
			
		</dd>


		<dt><span class=cmdDialog>Drawing Options</span></dt>
		<dd>Regardless of what overlap options are set,
		You have the option of drawing coverage circles at Head Height and Floor.
		Check the box for each circle you want drawn.</dd>


		<dt><span class=cmdDialog>Placement Options</span></dt>
		<dd>
			Specify the way in which speakers will be placed.
				<dl>
					<dt><span class=cmdDialog>Array Mode</span></dt>
					<dd>
						
							<dl>
								<dt><span class=cmdDialog>Simple</span></dt>
								<dd>Will create an array of the size specified in <span class=cmdDialog>Array Size</span>,
								and the spacing will be decided by the <span class=cmdDialog>Speaker Properties</span>.</dd>

								<dt><span class=cmdDialog>SmartFill</span></dt>
								<dd>You will select a closed polyline in ModelSpace,
								which represents the boundary of a room or space,
								and based upon the settings in <span class=cmdDialog>Speaker Properties</span>,
								a speaker grid will be calculated and placed within the polyline.</dd>
								<dd><span class=cmdDialog>Array Size</span> settings are ignored in this mode.</dd>

								<dt><span class=cmdDialog>StupidFill</span></dt>
								<dd>You will select a closed polyline in ModelSpace,
								which represents the boundary of a room or space,
								and based upon the settings in <span class=cmdDialog>ArraySize</span>,
								a speaker grid will be calculated and placed within the polyline.</dd>
								<dd><span class=cmdDialog>Speaker Properties</span> are ignored in this mode for grid placement,
								but are still used for drawing speaker coverage.</dd>

								<dt><span class=cmdDialogButton>?</span></dt>
								<dd>Opens a help dialog with short explanations for each of the array modes.</dd>

							</dl>
						
					</dd>

					<dt><span class=cmdDialog>Array Size</span></dt>
					<dd>In "Simple" and "StupidFill" modes,
					you specify the desired array size in the <span class=cmdDialog>Rows:</span> and <span class=cmdDialog>Columns:</span> fields.
					</dd>

					<dt><span class=cmdDialog>Array Base Point</span></dt>
					<dd>in "Simple" mode, the array will be be placed from a single point.
					This point represents either a corner, or the center,
					of the bounding box of the calculated coverage.
						
							- <span class=cmdDialog>TL</span> - Top-Left corner
							- <span class=cmdDialog>TR</span> - Top-Right corner
							- <span class=cmdDialog>MC</span> - Middle-center
							- <span class=cmdDialog>BL</span> - Bottom-Left corner
							- <span class=cmdDialog>BR</span> - Bottom-Right corner
						
					</dd>

					<dt><span class=cmdDialog>Scale:...</span></dt>
					<dd>Specify the insertion scale for the placed speaker blocks.</dd>
				</dl>
			
		</dd>

		<dt><span class=cmdDialogButton>OK</span></dt>
		<dd>Accept the current settings in the dialog,
		and proceed to speaker array placement.</dd>

		<dt><span class=cmdDialogButton>Cancel</span></dt>
		<dd>Exit the dialog, and place no speakers.</dd>
	</dl>



## Place the speaker grid in modelspace
Upon clicking <span class=cmdDialogButton>OK</span> on the Speaker Planner dialog,
you will be tasked with placing the speaker grid into modelspace.
The specific procedure depends on the Array Mode:

<dl>
	<dt>Simple</dt>
	<dd>Select a point.  This point represents the point on the bounding rectangle,
	as specified in <span class=cmdDialog>Array Base Point</span>.</dd>

	<dt>SmartFill or StupidFill</dt>
	<dd>Select a closed polyline.<dd>
</dl>

The specified speakers will be created in a grid,
along with the desired coverage circles.
The newly placed speaker blocks will have an ID of "#",
ready to be [[DeviceLabeller Command|labelled]].



## Things you probably want to do to the speakers

	
		- [[DeviceLabeller command|Label]] the speakers
		- [[DevLink command|Link]] the speakers to each other
	
