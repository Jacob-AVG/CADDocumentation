---
type: AutoCADCommand
commandName: PreviousPlot
blurb: Repeat the previous plot
aliases:
  - PreviousPlot
tags:
  - AutoCADCommand
cmdAliases:
  - PP
categories:
  - Plotting
dwgtypes:
  - "[[Any Drawing]]"
---
# PreviousPlot
Repeat the preview plot

---
## Use
Assuming you've previously plotted a single layout, or a view from within ModelSpace,
Plots again with the exact same plot settings.
Equivalent to running the [`plot`](https://help.autodesk.com/view/ACD/2023/ENU/?guid=GUID-89A23BE8-5844-49F1-A7AB-1DBCF2D75A4F) command, and selecting "\<\<Previous Plot\>\>",
but that could take upwards of 5 seconds.

Useful for plotting individual layouts directly to a printer or plotter, repeatedly.


---
## Related Commands
```dataview
TABLE WITHOUT ID
	link(file.link, commandName) AS " ", blurb as ""
FROM "AutoCAD Command Reference"
WHERE contains(categories, this.categories[0]) AND commandName != this.commandName
```

