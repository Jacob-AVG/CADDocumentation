---
type: AutoCADCommand
commandName: SpkrPlan
blurb: Perform a speaker coverage calculation of an area as selected by the user, draw speakers and coverage circles
aliases:
  - SpkrPlan
tags:
  - AutoCADCommand
cmdAliases: 
categories:
  - Planning
  - DevMan
dwgtypes:
  - "[[AV-100 - Floorplan]]"
---
# SpkrPlan
Perform a speaker coverage calculation of an area as selected by the user, draw speakers and coverage circles ^10441f

Placing speakers in a plan drawing can be a pain in the butt.
[[SpkrPlan Command|SpkrPlan]]'s purpose is to simplify the process of specifying and creating a grid of speakers.

>[!NOTE]
>This command requires that this drawing be part of a [[DeviceManager Command|DeviceManager]] project.

>[!NOTE]
>[[SetDrawingScaleType Command|SetDrawingScaleType]] will be automatically run if needed at the start of the command.

---
## Procedure
- [[#The Speaker Planner dialog|Specify Speaker Plan settings in the SpeakerPlanner dialog]]
- Place the speaker grid in modelspace


---
### The Speaker Planner dialog
![[SpkrPlan-Dialog.png|FloatRight]]

#### Speaker Properties
Select the speaker properties

<span class=cmdDialog>Device Type:</span>
>Select the specific device type. This list is populated by the project's [[DeviceManager Command|DeviceManager]] definitions.

<span class=cmdDialog>Ceiling Height:</span>
>Specify the height at which the speakers are to be mounted, in the units of the current drawing.

<span class=cmdDialog>Head Height:</span>
>Specify a reasonable head height, in the units of the current drawing. This value is used later for figuring out overlaps.

<span class=cmdDialog>Dispersion Angle:</span>
>Specify the dispersion angle of the speaker, in degrees.

---
#### Overlap Options
Speakers will be placed such that their sound fields will overlap by a specified amount, at a specified height. These settings are specified here.

<span class=cmdDialog>Edge-Center</span>
>The circles will overlap such that the edge of one circle is touching the center of the circle next to it.

<span class=cmdDialog>% Fill</span>
>Provide a % value in the adjacent edit box.  The speakers will be placed such that the coverage circles overlap by the specified percentage of the circle's diameter.

<span class=cmdDialog>Edge-Edge</span>
>The circles just touch at the edges.

<span class=cmdDialog>Head Height</span>
>The calculated overlap will occur at the supplied head height.

<span class=cmdDialog>Floor</span>
>The calculated overlap will occur at the floor.


---
#### Drawing Options
>Regardless of what overlap options are set, you have the option of drawing coverage circles at Head Height and Floor. Check the box for each circle you want drawn.


---
#### Placement Options
Specify the way in which speakers will be placed.

##### Array Mode
<span class=cmdDialog>Simple</span>
>Will create an array of the size specified in <span class=cmdDialog>Array Size</span>, and the spacing will be decided by the <span class=cmdDialog>Speaker Properties</span>.

<span class=cmdDialog>SmartFill</span>
>You will select a closed polyline in ModelSpace, which represents the boundary of a room or space, and based upon the settings in <span class=cmdDialog>Speaker Properties</span>, a speaker grid will be calculated and placed within the polyline.
><span class=cmdDialog>Array Size</span> settings are ignored in this mode.

<span class=cmdDialog>StupidFill</span>
>You will select a closed polyline in ModelSpace, which represents the boundary of a room or space, and based upon the settings in <span class=cmdDialog>ArraySize</span>, a speaker grid will be calculated and placed within the polyline. <span class=cmdDialog>Speaker Properties</span> are ignored in this mode for grid placement, but are still used for drawing speaker coverage.

<span class=cmdDialogButton>?</span>
>Opens a help dialog with short explanations for each of the array modes.


##### Array Size
In "Simple" and "StupidFill" modes,
you specify the desired array size in the <span class=cmdDialog>Rows:</span> and <span class=cmdDialog>Columns:</span> fields.


##### Array Base Point
in "Simple" mode, the array will be be placed from a single point.
This point represents either a corner, or the center,
of the bounding box of the calculated coverage.

- <span class=cmdDialog>TL</span> - Top-Left corner
- <span class=cmdDialog>TR</span> - Top-Right corner
- <span class=cmdDialog>MC</span> - Middle-center
- <span class=cmdDialog>BL</span> - Bottom-Left corner
- <span class=cmdDialog>BR</span> - Bottom-Right corner





<span class=cmdDialog>Insert Size:...</span>
>Feedback of the current insert scale for devices.

<span class=cmdDialogButton>Set DwgScaleType</span>
>Launches [[SetDrawingScaleType Command|SetDrawingScaleType]] in order to change the current placement scale for devices.

<span class=cmdDialogButton>OK</span>
>Accept the current settings in the dialog,
and proceed to speaker array placement.

<span class=cmdDialogButton>Cancel</span>
>Exit the dialog, and place no speakers.



---
### Place the speaker grid in modelspace
Upon clicking <span class=cmdDialogButton>OK</span> on the Speaker Planner dialog,
you will be tasked with placing the speaker grid into modelspace.
The specific procedure depends on the Array Mode:


Simple
>Select a point.  This point represents the point on the bounding rectangle, as specified in <span class=cmdDialog>Array Base Point</span>.

StupidFill
>Select a closed, rectangular polyline

SmartFill
>Select a closed polyline, or previously created [[MakePlanRoom Command|plan room]]


The specified speakers will be created in a grid,
along with the desired coverage circles.
The newly placed speaker blocks will have an ID of "#",
ready to be [[DeviceLabeller Command|labelled]].

---
## Things you probably want to do to the speakers
- [[ChangeDeviceSettings Command|Change]] the device settings
- [[UpdateDevices Command|Update]] the speakers based upon changes to [[DeviceManager Command|DeviceManager]]
- [[DeviceLabeller Command|Label]] the speakers
- [[DevLink Command|Link]] the speakers to each other

