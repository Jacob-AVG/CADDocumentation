---
type: AutoCADCommand
commandName: GearLister
blurb: List all functional gear blocks found in the current drawing, dump to a text file
aliases: 
tags:
  - AutoCADCommand
  - unreviewed
cmdAliases: 
categories:
  - Labels
  - DataDump
dwgtypes:
  - "[[AV-300 - Functional]]"
---
# GearLister
List all functional gear blocks found in the current drawing, dump to an Excel file ^5d2c73


## Command Flow
defined in 3001 - GearListerFast.lsp, GearListerFast does this:
```plantuml
:Ensure output settings;
switch (Get Export Mode?)
case ( IP )
  :GearListerForIP;
  kill
case ( Not IP ) 
  :GearListerFast (this);
  :perform a completeFunctionalScan;
  :store the scan in Modelspace;
  :Prep the data;
  :Choose which columns to export;
  :remove all data that doesn't matter;
  :store that in ModelSpace;
  :export to Excel;
  kill
```


- This command performs functions toward similar goals laid out in [[CompleteFunctionalScan]], but not with the completeness, some of the functionality of [[GearListerForIP Command|GearListerForIP]] is more robust

## Use
	[[GearLister command|GearLister]] exports a list of functional gear components, and their location information, from a functional drawing to an excel spreadsheet file.

[[GearListerSlow Command|GearListerSlow]]

# Old Documentation
See [[GearListerSlow Command|GearListerSlow]] for the old docs
