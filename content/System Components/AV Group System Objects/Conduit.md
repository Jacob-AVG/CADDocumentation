---
type: ComponentInDrawing
creation_date: 2024-03-02 22:57
factory: AutoCAD
composedOf:
  - "[[AcDbPolyline]]"
aliases: 
tags: 
drawings:
  - "[[AV-200 - Riser]]"
---
# Conduit

It's a [[AcDbPolyline|Polyline]], and its on [[layerforConduits]].

Created using [[MakeConduits Command|MakeConduits]]

Fillets are added using [[ConduitLoop Command|ConduitLoop]], the reverse is done with [[ConduitDLoop Command|ConduitDLoop]].
>[!NOTE]
>Conduits aren't made to jump over each other like [[Functional Cable|cables]] do.

Perhaps are deleted with the [[ConduitDelete Command]]