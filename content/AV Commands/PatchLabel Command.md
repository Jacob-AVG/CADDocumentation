---
type: AutoCADCommand
commandName: PatchLabel
blurb: Label connectors in a patchbay block
aliases:
  - PatchLabel
tags:
  - AutoCADCommand
  - unreviewed
cmdAliases: 
categories:
  - Patchbay
dwgtypes:
  - "[[AV-300 - Functional]]"
---
# PatchLabel
Label connectors in a patchbay block



## Use
		![[PatchLabel-Results.png|FloatRight]]
		Patchbays are impossible to use if there are no labels.
			The [[PatchLabel command|PatchLabel]] command allows you to create labels strips for a patchbay block created with [[PatchNew command|PatchNew]].


## Procedure
		
			- Select a patch panel block created with [[PatchNew command|PatchNew]].
			- If the patch panel block has not had [[PatchLabConfig command|PatchLabConfig]] run on it, it the command will be run now.
			- {{headerLink(text:Select a starting and optional ending connector.|id:patchlabsel)}}
			- {{headerLink(text:Provide the label settings and contents.|id:patchlabsets)}}
		


		### Select a starting and optional ending connector
				Select the starting and ending connector.
		



		### Provide the label settings and contents

				### The PatchLabel dialog
						![[PatchLabel-Dialog.png|FloatRight]]
						You will be presented with the PatchLabel dialog.
							Configure the location and type of labels, based upon the selections.
				

				### The series label dialog
						![[PatchLabel-Dialog-Series.png|FloatRight]]
						If you selected "Series" label mode in the previous dialog,
							you will now be presented with the series label dialog.
							Configure how the series of connectors will be labelled.
				
		
