---
type: ComponentInDrawing
creation_date: 2024-03-01 15:50
factory: AutoCAD
composedOf:
  - "[[AcDbCurve]]"
aliases:
  - 2dPolyline
tags:
---
# AcDbCurve
## C++
```c++
class AcDb2dPolyline : public AcDbCurve;
```

## File

dbents.h

## Description

The AcDb2dPolyline class represents the 2D polyline entity within AutoCAD.

## Notes

**Do not derive from this class.** Attempting to do so will cause your application to halt AutoCAD.