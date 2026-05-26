---
type: ComponentInDrawing
creation_date: 2024-03-01 14:17
factory: LISPSystem
composedOf:
  - "[[AcDbBlockReference]]"
aliases:
  - Bubble
tags: 
drawings: 
  - "[[AV-300 - Functional]]"
---
# Bubble
Represents a sort of tunnel through which [[Functional Cable|Cables]] can traverse between [[LayoutFrame|Frames]]
Meant to simplify reading drawings where cables must travel across drawings.

Placed in pairs with matching ID strings.
There should never 1 or more than 2 bubbles with the same ID.
The dwg# on each bubble should report the matching bubble's [[LayoutFrame|Frame]]'s drawing number.

Can be placed using [[Bubbler Command]], or during [[SingleCable Command|SingleCable]] or [[MultiCable Command|MultiCable]] commands.
Can be 'traversed' with the AutoCAD view with the [[LinkBubbles Command]]
[[BubbleFix Command|BubbleFix]] can be used to correct any ID errors


# GearLister
![[Contributes to CompleteFunctionalScan#^7d1845]]