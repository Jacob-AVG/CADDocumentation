---
type: ComponentInDrawing
creation_date: 2024-03-01 12:27
factory: AutoCAD
composedOf:
  - "[[AcDbEntity]]"
aliases: 
tags:
---
# AcDbPoint
## C++
```c++
class AcDbPoint : public AcDbEntity;
```

## File

dbents.h

## Description

The AcDbPoint class represents the point entity within AutoCAD. A point entity has a position value to locate it in space. It also has a normal vector, which is used to determine its extrusion direction and to determine the plane on which to display the point's graphics if they are something other than a "." (the PDMODE system variable controls this display). The point entity has a thickness that is its "length" in the direction of its normal vector (that is, its extrusion length).