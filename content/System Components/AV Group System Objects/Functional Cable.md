---
type: ComponentInDrawing
creation_date: 2024-03-01 14:10
factory: LISPSystem
composedOf:
  - "[[AcDbPolyline]]"
aliases:
  - Cable
tags:
drawings: 
  - "[[AV-300 - Functional]]"
---
# Functional Cable
Represents a cable.
Usually starts and ends at a connector, either on an [[Equipment Block]], or possibly a [[Functional Connector|loose connector]].

Can traverse a [[Drawing Traversal Bubble|bubble]] when needed to travel from [[LayoutFrame|Frame]] to Frame.

Created using [[SingleCable Command|SingleCable]], or [[MultiCable Command|MultiCable]].
Can be labelled using [[Labels Command|Labels]].

Can be [[LOOP Command|looped]] or [[DeLoop Command|DeLooped]]


# GearLister
![[Contributes to CompleteFunctionalScan#^7d1845]]