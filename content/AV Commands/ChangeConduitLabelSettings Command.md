---
type: AutoCADCommand
commandName: ChangeConduitLabelSettings
blurb: Change settings for selected conduit labels
aliases:
  - ChangeConduitLabelSettings
tags:
  - AutoCADCommand
  - unreviewed
cmdAliases:
  - CLabSettings
categories:
  - DevMan
dwgtypes:
  - "[[AV-200 - Riser]]"
---
# ChangeConduitLabelSettings
Change settings for selected conduit labels ^75b299



{{note(text:This command requires that this drawing be part of a [[DeviceManager Command|DeviceManager]] project.)}}
![[ConduitFill-Results.png|FloatRight]]
## Procedure

	
		- Select one or more conduit labels created using [[ConduitLabelFromDev command|ConduitLabelFromDev]].
		- Change any settings you want in the dialog.
	


## The ChangeConduitLabelSettings Dialog
![[ChangeConduitLabelSettings-Dialog.png|FloatRight]]
<dl>
	<dt><span class=cmdDialog>Label Creation</span></dt>
	<dd>Specify what label direction you would like to use.</dd>
	<dd>"Side-Left" and "Side-Right" are for labelling vertical segments.</dd>
	<dd>"Above-Left", "Above-Right", "Below-Left", and "Below-Right" are for labelling horizontal segments.</dd>

	<dt><span class=cmdDialog>Use System</span></dt>
	<dd>It may be necessary to define conduits as belonging to "Systems",
	allowing the contractor who is pulling the cable to group cable by systems to reduce the number of conduits used.
	If the selected conduit for the selected device has a system defined for it, you can check this box and have it included in the label contents.</dd>

	<dt><span class=cmdDialog>Label Contents</span></dt>
	<dd>Specify what properties should be displayed with the conduit label.
	You can specify to show the conduit contents, the conduit size, or both.
	You can also include the fill ratio.</dd>

	<dt><span class=cmdDialogButton>OK</span></dt>
	<dd>Accept the setting, and apply any changes to the conduit labels selected earlier.</dd>
</dl>

## Things you probably want to do with the conduit labels

	- [[UpdateConduitLabels command|Update]] the conduit label, based upon changes made within [[DeviceManager command|DeviceManager]].
