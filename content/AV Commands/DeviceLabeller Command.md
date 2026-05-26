---
type: AutoCADCommand
commandName: DeviceLabeller
blurb: Label devices in a variety of interesting ways
aliases: [DeviceLabeller]
tags: [AutoCADCommand,unreviewed]
cmdAliases:
  - "DevLab"
categories: [DevMan]
dwgtypes: 
  - "[[Any Drawing]]"
---
# DeviceLabeller
Label devices in a variety of interesting ways



## Use
		Device blocks are useless unless they are labelled with ID tags.
		The [[PutDevice command|PutDevice]] command has the ability to label devices during placement,
		but it may be desirable to place devices without labels, or re-label devices after they've been placed.
		Also, [[SpkrPlan command|SpkrPlan]] creates un-labelled device blocks.


## Procedure
		
			
				- {{headerLink(text:Set labelling options in dialog|id:devlabdlg)}}
				- {{headerLink(text:Label device blocks|id:devlabuser)}}
			
		

		### Set labelling options in the DeviceLabeller dialog
				![[DeviceLabeller-Dialog.png|FloatRight]]

				<span class=cmdDialog>Labelling</span>
						Define the contents of the label.
						Devices are labelled in an incrementing fashion
						

						<span class=cmdDialog>Prefix</span>Provide a constant prefix which will be concatenated to the beginning of the label string, with a hyphen.
						

						<span class=cmdDialog>Suffix</span>Provide a constant suffix which will be concatenated to the end of the label string, with a hyphen.
						

						<span class=cmdDialog>Start #</span>Provide the desired starting number.
									If <span class=cmdDialog>Safe Mode</span> is set to "Only Empty Devices",
									and there is already a block with the specified label,
									the Start # will be incremented until that is no longer the case.
						

						<span class=cmdDialog>Preview</span>Generates a preview of the next available label,
									as per the <span class=cmdDialog>Labelling</span> and <span class=cmdDialog>Safe Mode</span> settings.
									The generated device label will be composed in the following way:
									[Prefix]-[Start #]-[Suffix]
									If there is no prefix, a hyphen won't be used at the beginning.
									If there is no suffix, a hyphen won't be used at the end.

						
				

				<span class=cmdDialog>Blocks</span>
						Select which kinds of devices to be affected by the [[DeviceLabeller command|DeviceLabeller]]:


						<dl>
							<dt><span class=cmdDialog>Both</span></dt>
							<dd>All devices are able to be labelled.</dd>
							
							<dt><span class=cmdDialog>Devices</span></dt>
							<dd>Only hexagonal device blocks are able to be labelled.</dd>

							<dt><span class=cmdDialog>Speakers</span></dt>
							<dd>Only wall and ceiling speaker devices blocks are able to be labelled.</dd>
						</dl>
				

				<span class=cmdDialog>Selection Method</span>
						Select the device selection method:

						<dl>
							<dt><span class=cmdDialog>Manual Selection</span></dt>
							<dd>You will manually select the devices you want labelled.</dd>

							<dt><span class=cmdDialog>All Blocks in DWG</span></dt>
							<dd>You will not be given the chance to select devices, they will all be selected.</dd>
						</dl>
				

				<span class=cmdDialog>Safe Mode</span>
						Select how to deal with devices which have already been labelled:
						<dl>
							<dt><span class=cmdDialog>Only Empty Devices</span></dt>
							<dd>Only devices whose Tag attribute is empty or "#" will be labelled.</dd>

							<dt><span class=cmdDialog>All Devices (DANGER)</span></dt>
							<dd>All devices will be able to be re-labelled.
							Duplicate checking will also be disabled if this option is selected.
							This is a really dangerous option, which is why it says <span class=cmdDialog>DANGER</span> next to it.
							Be careful!</dd>
						</dl>
				

				<span class=cmdDialogButton>Reset All Labels</span>Resets the labels in all device blocks in the current drawing to "#".
				

				<span class=cmdDialogButton>OK</span>Accept the current labelling settings,
						and proceed to {{headerLink(text:label device blocks|id:devlabuser)}}.
				

				<span class=cmdDialogButton>Cancel</span>Exit the command, don't label any devices.
				
					
		


		### Label device blocks
				You will be sent back out to modelspace, with the following prompt:

				<span class=cmdPrompt>Select Objects:</span>

				
				Select any device blocks you would like to label.
					You may select them one at a time, or many at once.
					If you select many at once, they will be labelled in the order in which they were created.

				Press <span class=keyboardKey>Enter</span> or <span class=keyboardKey>Cancel</span> at any time to stop labelling devices.


				After devices have been labelled, and the [[DeviceLabeller command|DeviceLabeller]] has been terminated,
					each individual labelling event may be undone one at a time, using the built-in AutoCAD command [[Undo command|Undo]].
					
		
