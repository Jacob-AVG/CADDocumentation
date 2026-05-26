---
type: AutoCADCommand
commandName: UpdateConduitLabels
blurb: Update conduit labels to match DevManager definitions
aliases:
  - UpdateConduitLabels
tags:
  - AutoCADCommand
  - unreviewed
cmdAliases:
  - CondUpdate
  - ConduitSync
categories:
  - DevMan
dwgtypes:
  - "[[AV-200 - Riser]]"
---
# UpdateConduitLabels
Update conduit labels to match DevManager definitions ^2245b6



{{note(text:This command requires that this drawing be part of a [[DeviceManager Command|DeviceManager]] project.)}}
![[ConduitFill-Results.png|FloatRight]]
## Procedure
Select conduit labels created with [[ConduitFillFromDev Command|ConduitFillFromDev]],
and press <span class=keyboardKey>Enter</span>, and all selected label blocks will be re-created to reflect changes made in [[DeviceManager Command|DeviceManager]].

## Things you probably want to do with the conduit labels

	- [[ChangeConduitLabelSettings command|Change]] the conduit label settings, to change the label contents.
