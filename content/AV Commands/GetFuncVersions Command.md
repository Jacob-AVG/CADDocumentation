---
type: AutoCADCommand
commandName: GetFuncVersions
blurb: Get a list of all functional blocks, organized by AutoCAD version of the file
aliases:
  - GetFuncVersions
tags:
  - admin
  - unreviewed
cmdAliases: 
categories:
  - Admin
dwgtypes:
  - "[[AV-300 - Functional]]"
---
# GetFuncVersions
Get a list of all functional blocks, organized by AutoCAD version of the file



## Use
		Due to file format conflicts, it is occassionally useful to see how many or which functional blocks are of what file format.
		This tool was created when we had a variety of versions of AutoCAD running, and the MakeGear code had not been updated to handle different file versions.
		Functional blocks created in a newer version could not be inserted if using an older version, so this tool was created with the purpose of finding and down-grading blocks.




## Procedure
		![[GetFuncVersions.png|FloatLeft]]
		Upon running [[GetFuncVersions command|GetFuncVersions]], the functional block library will be scanned, 
		and a dialog is displayed detailing how many of each file format exist.
		Clicking on any given version button (not "Cancel") will export the list of functional blocks of that version to a plain-text document.
