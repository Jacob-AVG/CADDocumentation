---
type: ComponentInDrawing
creation_date: 2024-03-12 13:16
factory: LISPSystem
composedOf:
  - "[[AcDbDatabase]]"
aliases: 
tags: 
dwgtypes:
  - "[[AV-000 - General]]"
  - "[[AV-100 - Floorplan]]"
  - "[[AV-200 - Riser]]"
  - "[[AV-300 - Functional]]"
  - "[[AV-400 - Rack]]"
  - "[[AV-500 - Panel]]"
  - "[[AV-600 - Detail]]"
---
# Any Drawing


### Commands for `=this.file.name`
```dataview
TABLE blurb
from "AutoCAD Command Reference"
where contains(dwgtypes, this.file.link)
```