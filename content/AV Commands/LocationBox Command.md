---
type: AutoCADCommand
commandName: LocationBox
blurb: Draw a box around some gear, label it with a name
aliases:
  - LocationBox
tags:
  - AutoCADCommand
cmdAliases: 
categories: 
dwgtypes:
  - "[[AV-300 - Functional]]"
---
# LocationBox
`= this.blurb `

Generates a [[Location Box]]

![[Location Box#Location Box]]

Location boxes allow for more specificity in defining the location for a given component.

## Procedure
![[LocationBoxes.png|FloatRight]]<span></span>
- [[#Draw the location box]]
- [[#Provide a label]]

## Draw the location box
You can create a location box in 3 different ways:
- Manually specify opposite corners of a rectangle.  Works exactly like the [`Rectangle`](https://help.autodesk.com/view/ACD/2023/ENU/?guid=GUID-188B2DDA-6CD8-4D37-BF26-E6CF27C34C75) command.
- Manually specify points on an arbitrary polyline.  Works similar to the [`Polyline`](https://help.autodesk.com/view/ACD/2023/ENU/?guid=GUID-11883C70-6435-4F80-8FB4-F6E933B8FD94) command.
- Select components in the drawing, and a rectangle will be automatically created which envelops the selected components, and adds a margin, based upon the settings in [[LocationBoxOptions Command|LocationBoxOptions]]

You will generally get better results by doing it manually.

## Provide a label
A [[AcDb2dPolyline|Polyline]] entity will be created for the location box.
An [[AcDbMText|MText]] entity will also be created, and the text editor interface will be activated, allowing you to type a label, change the width, the linebreaks, etc.
The MText entity is created with a background mask, so that it occludes the location box polyline.



#todo reference the Completefunctionalscan article in here to wrap up it's contribution to scans
## Things that you probably want to do to location boxes

- Eventually, you'll need to add some components to the inside of a location box, and it won't be big enough, or you'll remove some, and need to make it smaller. You can use the [`stretch`](https://help.autodesk.com/view/ACD/2023/ENU/?guid=GUID-F000A502-D39E-4D31-A8E2-4A626473FB72) command to make the box bigger or smaller.  After changing the box size, run [[LocFix Command|LocFix]] to re-align the text to the center of the bottom.
- You'll probably be putting a [[Device Block|device]] in the box.  It should go in the top-right corner of the box, not touching the edges.
- The following commands use the relationship between functional components, location boxes, cable labels, and devices to compile schedules.

- [[GearLister Command|GearLister]]
- [[CablePullSchedule Command|CablePullSchedule]]
- [[CableLister Command|CableLister]]

>[!NOTE]
> Location boxes can be nested.  The locations will be concatenated during any of the above data extraction tools, to provide the specific locations.

## Things you shouldn't do to location boxes
- Never move the text or the polyline individually.  The text should always be in the middle of the bottom line of the box. If it's not, tools that extract information from location boxes won't know what text to look at.
- Never delete one of the text or the polyline.  If you are deleting a location box, delete both.
