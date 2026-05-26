---
type: AutoCADCommand
commandName: "PowerAndHeatLoadCalculator"
blurb: Calculate power and Heat Load for parts
aliases: []
tags: [AutoCADCommand]
cmdAliases:
categories: [Parts]
dwgtypes:
  - "[[Any Drawing]]"
---

# PowerAndHeatLoadCalculator Command
---
![[PowerAndHeatLoadCalculator.png]]
## Browsing

### Search
The list of available selectable parts is first limited based upon the contents of the search field. Only parts whose combined Manufacturer, Model, and Descriptions contain the search field will be displayed.

### Only Power/heat parts
The list of selectable parts is then limited based upon the setting of this checkbox. If this checkbox is checked, then only parts that contain information for power or heat will be displayed.

### Manufacturer
The list of manufacturers of parts that match the current search field. Selecting a manufacturer will update the list of models

### Model
The list of models that match the current search field. Selecting a model will set it as current, displaying that part's information in the Part Information section

### Edit Part
The [[PartsManager Command]] will be displayed for the currently selected part. Saved changes to that part will be reflected upon returning to this dialog

### New Part
The [[PartsManager Command]] will be displayed for a new part. The saved new part will be available for use upon returning to this dialog 

### +
Adds the currently selected part to the table on the right. Can also be used to duplicated items in the table, it that's what was selected last

-
Removes the currently selected part from the table on the right.

The listbox beneath the + and - buttons displays a summary of the relevant power and heat information for the currently selected part

### The big table that looks like a spreadsheet
It looks just like that spreadsheet. Watch the numbers change ooo math pretty

The table itself doesn't do much here, except allow selection which can control duplication or removal with the + and - buttons

## CAD Block
We can use this information to create and update a block in a CAD drawing

### New
Create and place a new PowerAndHeatLoadCalculation table block in the current drawing

### Update
Having selected a PowerAndHeatLoadCalculation table block at the start of the command and made some changes in this dialog, update the previously selected table. Note: If you aren't actually changing anything in the table, you may be looking for [UpdatePowerTables](https://alignedvisiongroupcom.sharepoint.com/sites/AutoCADTools/SitePages/UpdatePowerTables.aspx)

### To Excel
Export the PowerAndHeatLoadCalculation table to a new Excel spreadsheet

