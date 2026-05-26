---
type: ComponentInDrawing
creation_date: 2024-03-01 12:04
factory: LISPSystem
composedOf:
  - "[[AcDbBlockReference]]"
aliases:
  - Frame
tags: 
drawings:
  - "[[AV-000 - General]]"
  - "[[AV-200 - Riser]]"
  - "[[AV-300 - Functional]]"
  - "[[AV-500 - Panel]]"
---
# Layout Frame
The layout frame defines a view area, a reasonable amount of space for laying out functional schematic drawings.

Everything inside of a frame will be within the visible range of a frame.

Frames are created using the [[FrameManager Command|FrameManager]] command

Frames are meant to be synced with a [[Titleblock]] on a similarly named [[AcDbLayout]]



# GearLister
Contributes to [[CompleteFunctionalScan]]. The frame represents the top-level container of the scan, and is key to the purpose of the scan.