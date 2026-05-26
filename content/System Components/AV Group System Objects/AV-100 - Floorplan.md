---
type: ComponentInDrawing
creation_date: 2024-03-04 16:12
factory: LISPSystem
composedOf:
  - "[[AcDbDatabase]]"
aliases:
  - Floorplan
tags: 
---
# AV-100 - Floorplan

### Commands Specifically for `=this.file.name`
```dataview
TABLE blurb
from "AutoCAD Command Reference"
where contains(dwgtypes, this.file.link)
```