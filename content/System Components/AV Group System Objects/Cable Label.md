---
type: ComponentInDrawing
creation_date: 2024-03-01 14:42
factory: LISPSystem
composedOf:
  - "[[AcDbBlockReference]]"
aliases:
  - Label
tags: 
drawings: 
  - "[[AV-300 - Functional]]"
---
# Cable Label
Represents a label on a [[Functional Cable|Cable]].
Any [[Functional Cable|Cable]] can be labelled.
Meant to be placed in pairs.
With a very small number of exceptions, the label value should be unique in the drawing.

# Commands
- Placed using [[Labels Command|Labels]]
- Deleted in pairs or with the cable using [[DeleteLabels Command|DeleteLabels]] or [[DeleteCablesAndLabels Command|DeleteCablesAndLabels]]
- Exported to excel for printing using [[DumpLabels Command|DumpLabels]]
