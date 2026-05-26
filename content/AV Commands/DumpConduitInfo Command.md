---
type: AutoCADCommand
commandName: DumpConduitInfo
blurb: Export just the conduit information from the device definitions
aliases:
  - DumpConduitInfo
tags:
  - AutoCADCommand
  - unreviewed
cmdAliases: 
categories:
  - DevMan
  - DataDump
dwgtypes:
  - "[[AV-200 - Riser]]"
---
# DumpConduitInfo
Export just the conduit information from the device definitions



## Use
		You may find a report on the conduits and contents by device type to be a useful tool.



## Procedure
		Compiles all conduit information for all devices defined in [[DeviceManager command|DeviceManager]],
		and exports it to a plain-text document.
		
		{{note(text:Probably eventually useless when [[CablePullSchedule command|CablePullSchedule]] works.)}}
