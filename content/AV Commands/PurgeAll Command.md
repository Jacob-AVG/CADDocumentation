---
type: AutoCADCommand
commandName: PurgeAll
blurb: Purge all unused entities from the drawing
aliases:
  - PurgeAll
tags:
  - AutoCADCommand
cmdAliases: 
categories:
  - Cleanup
dwgtypes:
  - "[[Any Drawing]]"
---
# PurgeAll
Purge all unused entities from the drawing



Perform a complete purge of all unused elements from the current drawing. The following categories will be entirely purged:

- Blocks
- Detail View Style
- Dimension Styles
- Groups
- Layers
- Linetypes
- Materials
- Mline Styles
- Multileader Styles
- Plot Styles
- Section View Styles
- Shapes
- Table Styles
- Text Styles
- Visual Styles




Equivalent to running [`Purge`](https://help.autodesk.com/view/ACD/2023/ENU/?guid=GUID-D68BA47B-A79D-4F58-9715-0569CC24BCEF), selecting the All option, and choosing Yes to "Purge Everything?".
