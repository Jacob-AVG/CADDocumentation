---
type: ComponentInDrawing
creation_date: 2024-03-14 13:50
factory: LISPSystem
composedOf:
  - "[[AcDbBlockReference]]"
aliases:
  - PlanRoom
tags: 
dwgtypes:
  - "[[AV-100 - Floorplan]]"
---
# Plan Room
Represents a room on a floorplan. Should ideally be drawn atop an XREF drawing that represents a building's floorplan, but PlanRooms can be created without an XREF just as easily.

- Created using [[MakePlanRoom Command|MakePlanRoom]]
- Edit the shape with [[EditPlanRoomShape Command|EditPlanRoomShape]]
- Edit the information with [[EditPlanRoomInfo Command|EditPlanRoomInfo]]
- Copy from the floorplan to the RCP within the same drawing to capture the room in both instances.

# MakeRiserFromFloorplans
Is included in the [[MakeRiserFromFloorplans Command|MakeRiserFromFloorplans]] scan.
#todo Include some section of the MakeRiserFromFloorplan explanation