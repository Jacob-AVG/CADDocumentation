---
type: ComponentInDrawing
creation_date: 2024-03-01 12:40
factory: LISPSystem
composedOf:
  - "[[AcDbBlockReference]]"
aliases:
  - Device
tags: 
drawings:
  - "[[AV-000 - General]]"
  - "[[AV-100 - Floorplan]]"
  - "[[AV-200 - Riser]]"
  - "[[AV-300 - Functional]]"
---
# Device Block
Represents an infrastructure endpoint. Represents the collection of the following information:
- A colloquial description of what is at a location
- The power requirements at that location
- The comm requirements at that location
- Conduit required to terminate at that location
- The cable complements inside of those conduits
- The box(es) required to support the previous requirements

# Really just a symbol
It's just a block, it gets put wherever it is needed, it can be copied, it can be deleted, it has attributes to represent the Type and ID of the device, and within certain bounds, those values can be updated however is desired.

# More than just a symbol
Tied to the [[DeviceDefinition]], the symbol represents all of the above information, and can carry that information through the entire project.

# MakeRiserFromFloorplans
Is included in the [[MakeRiserFromFloorplans Command|MakeRiserFromFloorplans]] scan
#todo include some section of the MakeRiserFromFloorplan explanation
# GearLister
![[Contributes to CompleteFunctionalScan#^7d1845]]

# Commands
- Define using [[DeviceManager Command|DeviceManager]]
- Place using [[PutDevice Command|PutDevice]]
- Label using [[DeviceLabeller Command|DeviceLabeller]]
