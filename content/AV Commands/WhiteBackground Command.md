---
type: AutoCADCommand
commandName: WhiteBackground
blurb: Make the background of AutoCAD white
aliases:
  - WhiteBackground
tags:
  - AutoCADCommand
cmdAliases: 
categories:
  - Environment
dwgtypes:
 - "[[Any Drawing]]"
---
# WhiteBackground
Make the background of AutoCAD white

---
## Related Commands
```dataview
TABLE WITHOUT ID
	link(file.link, commandName) AS " ", blurb as ""
FROM "AutoCAD Command Reference"
WHERE contains(categories, this.categories[0]) AND commandName != this.commandName
```
