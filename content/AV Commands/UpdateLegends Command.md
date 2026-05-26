---
type: AutoCADCommand
commandName: UpdateLegends
blurb: Update in-place or create and insert the standard tables
aliases:
  - UpdateLegends
tags:
  - AutoCADCommand
  - unreviewed
cmdAliases: 
categories:
  - DevMan
  - Legend
dwgtypes:
  - "[[AV-000 - General]]"
---
# UpdateLegends
Update in-place or create and insert the standard tables ^b63c41



{{note(text:This command requires that this drawing be part of a [[DeviceManager Command|DeviceManager]] project.)}}
Thanks to the large quantity of information stored with the [[DeviceManager Command|DeviceManager]] definitions,
the creation of various legends has been greatly simplified.

This command will automatically update the following legends based upon the settings for every device in the [[DeviceManager Command|DeviceManager]] definition.

	- Device legend
	- Cable type schedule
	- Power & Comm symbols legend



![[BigDevTable.png|Full]]
![[CableTable.png|Full]]
![[PowerTable.png|Full]]


{{note(text:The power & comm symbols legend's footnotes can be [[PowerCommNotesOverride Command|overridden]].)}}
