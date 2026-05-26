---
tags: 
type: CADSystemConcept
---




# How different components are meant to interact with GearLister
## Functional Blocks
Functional blocks blocks created with [[MakeGear Command|MakeGear]] and placed with [[PutGear Command|PutGear]].
The following properties can be extracted using [[GearLister Command|GearLister]]:

### Manufacturer
The manufacturer name provided during [[MakeGear Command|MakeGear]], or the contents of the MANU attribute in an attributed block.

### Model
The model name provided during [[MakeGear Command|MakeGear]], or the contents of the MODEL attribute in an attributed block.

### Description
The description provided during [[MakeGear Command|MakeGear]], or the contents of the DESC attribute in an attributed block.

~~### ID
The ID is extracted from the "ID" attribute in the functional gear block.

~~### IP
The IP address is extracted from the "IP" attribute in the functional gear block.

### Notes
The Notes attribute has replaced the ID and IP attributes. It is meant to capture generic notes about a specific instance of a piece of gear, or there is some plan to be able to use structured headers, or tags in the notes attribute,.

Certain specific types of block are handled differently:

## CardFrames
Blocks created with [[MakeCardFrame Command|MakeCardFrame]] will report as if the frame and each individual card were separate components.
Partial cardframes must be handled carefully:

- [[GearLister Command|GearLister]] will only report on a specific cardframe once.
If during the selection process, you select 2 partials from the same block,
[[GearLister Command|GearLister]] will only report as if it's a single cardframe.
If you select a partial cardframe and it's parent, it will still only report as if it's a single cardframe.

- [[GearLister Command|GearLister]] will only use the room, Dwg, and location info from only one instance.
If the parent frame block is selected, GearLister will use its info,
else [[GearLister Command|GearLister]] will use the first partial created in the drawing.
- If you need 2 identical cardframes, use [[CFClone command|CFClone]] to create the second, don't just copy.
If you copy, [[GearLister Command|GearLister]] will under-report on the GearFrame.

## Arrows
Arrows placed using [[CArrow Command|CArrow]] or [[SingleCable Command|SingleCable]] will be extracted as if they are a device with no manufacturer or model,
and a description of "External Connection".

## Spares
Spares placed using [[CSpare Command|CSpare]] or [[SingleCable Command|SingleCable]] will be extracted as if they are a device with no manufacturer or model,
and a description of "Spare".

## Wallwarts
Wallwarts placed using [[WallWart Command|WallWart]] or [[SingleCable Command|SingleCable]] will be extracted as if they are a device with no manufacturer or model,
and the contents of the attribute will be used for the description.


## Frames
Frames placed using [[PutFrame Command|PutFrame]] or [[PutFrames Command|PutFrames]].
The following properties can be extracted using [[GearLister Command|GearLister]]:

### Room Name
The room name provided during [[PutFrame Command|PutFrame]], or edited in the attribute editor.

### Room Number
The room number provided during [[PutFrame Command|PutFrame]], or edited in the attribute editor.

### Dwg Number
The drawing number provided during [[PutFrame Command|PutFrame]] or [[PutFrames Command|PutFrames]],
or edited in the attribute editor.




## Location Boxes
![[GearLister-Sample-LocBox.png|FloatRight]]Location boxes created with [[LocationBox Command|LocationBox]].
A component is considered to be in a location if the component is within the confines of a location box.
Location boxes can be nested; the result is that the locations will be concatenated.

In the nearby image, you can see a "SONY ~ BRC-H900" camera, within some nested location boxes:

- If the camera were only in the inner location box, its location would report as "CAMERA - ABOVE A/V ROOM".
- As it is drawn, the location would report as "CAMERA - ABOVE A/V ROOM - IN - AUDITORIUM #3".


## Device Blocks
For each component block, [[GearLister Command|GearLister]] will attempt to locate a device block to associate with.
The tool will check for the following cases:

- If there is a device block intersecting with this component, use that device block.
- If there is only a single device block in the same location box as this component, use that device block.
- If there are more than 1 device block in the same location box as this component, find the closest one to this component's insertion point.
- If there are no device blocks in the same location box as this component, move out one location box level, and do the last 2 checks again.
- If there are no device blocks sharing a location box with this component, it is not associated with a device.


---
#todo Move this section into another file
# Device Association in GearLister
## One device for multiple components
![[GearLister-Sample-SingleDevMultipleComps.png|FloatRight]]
In the image to the right, all 4 components within the location "AV ROOM 119 - PRODUCTION DESK" will be associated with the device "DESK-103"

The placement of the device block (top-right corner) is a reasonable location for a device block shared by multiple devices across a location box.


## One device for each component
![[GearLister-Sample-DevPerComp.png|FloatRight]]
In the image to the right, each of the speaker components has a device block inserted on its lower frame.
Each of these speaker components will associate with the device block intersecting with it.
The placement of the device blocks (middle of lower frame) is a good location for a device block that should be associated with a specific component.

## Unrealistic problematic example
![[GearLister-Sample-Mixed.png|FloatRight]]
Intersections are the most certain way of ensuring that a component and a device will be associated.
In the image on the right, the speaker on the left intersects with the device block "S1-12".
Even though "S1-11" is much closer to the speaker's insertion point, because there is an intersection, "S1-12" will be taken for the device association.

In the image on the right, the speaker on the right is NOT guaranteed to be associated with "S1-14", because they don't actually intersect.
"S1-13" will be used, because it is the closest device block to the speaker's insertion point.