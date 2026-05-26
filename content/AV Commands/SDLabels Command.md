---
type: AutoCADCommand
commandName: SDLabels
blurb: Label both ends of some cables with source-destination labels
aliases:
  - SDLabels
tags:
  - AutoCADCommand
  - unreviewed
cmdAliases:
  - SDLS
categories:
  - Cables
  - Labels
dwgtypes:
  - "[[AV-300 - Functional]]"
---
# SDLabels
Label both ends of some cables with source-destination labels



Along with wire [[Labels Command|labels]],
which will be exported to create real cable labels,
functional wires should also be labelled in such a way that the destination is clear,
even if the cable joins a bundle, or routes through a bubble.
[[SDLabels Command|SDLabels]] creates these labels.


![[SDLabels.png|FloatRight]]
## Procedure

	
		- Specify a start and end label
		- Click <span class=cmdDialogButton>Apply Labels</span>
		- Select a cable. the labels will be created immediately,
		and you will be returned to the dialog.
		- Repeat, or click <span class=cmdDialogButton>End Labelling</span> to end labelling
	



![[SDLabelsDialog.png|FloatRight]]
## The SDLabels dialog

	<dl>
		<dt><span class=cmdDialog>From:</span></dt>
		<dd>The text here will be placed on the close end of the selected cable.</dd>

		<dt><span class=cmdDialog>To:</span></dt>
		<dd>The text here will be placed on the far end of the selected cable.</dd>

		<dt><span class=cmdDialogButton>Apply Labels</span></dt>
		<dd>Go label a cable.</dd>

		<dt><span class=cmdDialogButton>End Labelling</span></dt>
		<dd>Close the dialog and stop labelling.</dd>
	</dl>


This command is a more complex version of [[SDLabel Command|SDLabel]]
