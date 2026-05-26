---
type: ComponentInDrawing
creation_date: 2024-03-01 15:50
factory: AutoCAD
composedOf:
  - "[[AcDbCurve]]"
aliases:
  - 3dPolyline
tags:
---
# AcDb3dPolyline

## C++
```c++
class AcDb3dPolyline : public AcDbCurve;
```

## File

dbents.h

## Description

The AcDb3dPolyline class represents the 3D polyline entity within AutoCAD.

## Notes

**Do not derive from this class.** Attempting to do so will cause your application to halt AutoCAD.