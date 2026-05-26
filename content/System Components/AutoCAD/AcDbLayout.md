---
type: ComponentInDrawing
creation_date: 2024-03-01 12:33
factory: AutoCAD
composedOf:
  - "[[AcDbPlotSettings]]"
aliases:
  - Layout
  - Paperspace
tags:
---
# AcDbLayout
A space that represents a single printed page.

One [[Drawing File]] will contain several layouts, each representing a different page of a printed package.

## C++
```c++
class AcDbLayout : public AcDbPlotSettings;
```

## File

dblayout.h

## Description

An AcDbLayout object stores characteristics of each paperspace layout. Layout objects are stored in an AcDbDictionary object with an ACAD_LAYOUT key, allowing easy iteration and indexing.

## Remarks

When calling AcDbLayout::getPlotSettingsName() (which is inherited from AcDbPlotSettings), you should check the return string for NULL before attemping to access it. An empty string is a valid value for getPlotSettingsName(), and the method will return Acad::eOk for a NULL name.