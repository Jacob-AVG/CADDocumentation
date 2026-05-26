---
type: AutoCADCommand
commandName: Labels
blurb: Create labels from cable selection
aliases:
  - Labels
tags:
  - AutoCADCommand
cmdAliases:
  - LL
categories:
  - Labels
dwgtypes:
  - "[[AV-300 - Functional]]"
---
# Labels
Create labels from cable selection

---
## Use
Cables placed in a functional drawing require labels to act as unique identifiers.
The labels will also be created as Brady label strips to be applied to the installed cable on-site.
The [[Labels Command|Labels]] command allows you to quickly and easily label cables.

---
#Todo - Move the standards section into a new file
## Standards
The labelling of functional cables should follow the following guidelines, as a general rule of thumb. 
Specific project requirements may override these guidelines.

### Prefix
This should be a single letter designating the type of signal, not the type of cable.
This would allow at a glance of the wire number to know what system it would connect to.
An example would be a twisted pair cable could be used as video [DM], data, or control; a glance at the wire number would tell the reader that it would connect to that system.

Here are the recommended prefixes:

| Prefix | Use                                                                                                           |
| ------ | ------------------------------------------------------------------------------------------------------------- |
| A      | Audio, Generic                                                                                                |
| B      | Blu-Link                                                                                                      |
| C      | Control Generic<br>- RS232<br>- Contact Closure<br>- Cresnet<br>- I/O<br>- Relay                              |
| D      | Data (ethernet)                                                                                               |
| E      |                                                                                                               |
| F      | Fibre<br>- Note: Fibre can also be specified as V, D, or C, but if it is just a dry fibre line, F can be used |
| G      |                                                                                                               |
| H      |                                                                                                               |
| I      | AVOID - Looks like a 1                                                                                        |
| J      |                                                                                                               |
| K      |                                                                                                               |
| L      | Line Level Audio                                                                                              |
| M      | Microphone Level Audio                                                                                        |
| N      | Sync<br>- Video<br>- Audio                                                                                    |
| O      | AVOID - Looks like 0 (zero)                                                                                   |
| P      | Power                                                                                                         |
| Q      |                                                                                                               |
| R      | RF<br>- Wireless mic antenna<br>- Hearing assis antenna                                                       |
| S      | Speaker                                                                                                       |
| T      | Telephone                                                                                                     |
| U      | USB                                                                                                           |
| V      | Video Generic                                                                                                 |
| W      |                                                                                                               |
| X      | Intercom                                                                                                      |
| Y      |                                                                                                               |
| Z      |                                                                                                               |




### Number
This number should be a four-digit number for mid to large systems.
A small system could get away with a three-digit number if required.

The first digit could be used to dictate a separate room or system, for example:
>1000 series for Room A

>2000 series for Room B

The second number could be used to dictate a level inside the system, for example:
>1100 series for input into the DSP

>1200 series for outputs of the DSP

This will help finding number series in a drawing.

The third number could increase from 1 to 99 to follow the number of inputs and outputs.
A good standard of practice would be to reserve a number if an input is skipped or not used, for example:
>Using an eight-input device and only inputs 1 - 4 and 7, 8 are used at the point of creating the wire numbers.
>The wire numbers should be labeled A1101, A1102, A1103, A1104, A1107, and A1108 respectively (using the 1100 series numbers).
>This would allow for a wire to be added to input 5 and not having to change the numbering scheme.
>This may not work in all instances of changes to system, but should cover the minor adds and deletes.


### Suffix
Although not always required for wire numbers, the suffix can be used for some specific reasons, for example:

- In a stereo system, suffixes could be L (left) and R (right). This would ease connecting stereo devices in the system and keeping straight which is the left and right inputs/outputs.
	- A1101L - Left signal
	- A1101R - Right signal
- In an intercom system with multiple channels, the suffix can be used for channels A, B, C, D, etc.
	- X1101A - Channel A
	- X1101B - Channel B
	- X1101C - Channel C
	- X1101D - Channel D
- Some proprietary systems may require a suffix.  Crestron DM-CAT has 3 elements that can benefit from a suffix.
	- V1101D - D portion of cable
	- V1101M - M portion of cable
	- V1101N - Net portion of cable


---
## Procedure

- [[#Specify labelling settings in the dialog]]
- [[#Select a cable to which you'd like to apply the current label.]]
- Repeat step 2 until all necessary cables have been labelled.


### Specify labelling settings in the dialog
![[LabelsDialog.png|FloatRight]]The Labels dialog will be displayed, which allows you to specify all labelling settings.

<span class=cmdDialog>Empty labels</span>
Check this if you would like to create labels with no text in them.  The "label information" section will be disabled.


<span class=cmdDialogButton>Previous Label</span>
Click this button to select a previously placed label.  
The selected label's prefix and number will be used in the labels dialog.



<span class=cmdDialog>Cable Prefix:</span>
Specify the prefix to be used with the label.  Generally this is a single letter.  We do not use hyphens in our cable labels.


<span class=cmdDialog>Desired Cable Number:</span>
Specify the desired starting cable number.  The tool will automatically figure out what the next available number is, given the current prefix and starting number.
This number will automatically increment while labelling cables.


<span class=cmdDialog>Use a set length</span>
Check this if you would like the tool to automatically pad the label out to a specific length
Supply the target length in the accompanying edit box.


<span class=cmdDialog>Override Mode</span>
Defines the current override mode.  Select from the following options:
- <span class=cmdDialog>Safe</span>
	- Never creates a duplicate label, will simply skip numbers if there is already a label with the current number.
- <span class=cmdDialog>Confirm</span>
	- If the tool is about to create a duplicate label, will ask the user to confirm first.
- <span class=cmdDialog>Override</span>
	- Doesn't give a shit, just creates labels regardless of duplication potential.

<span class=cmdDialog>Next available label:</span>
Provides a preview of the next available label.

<span class=cmdDialog>Label Creation</span>
Defines the current creation mode.  Select from the following options:

<span class=cmdDialog>Both (where allowed)</span>
Creates labels on both ends of the selected cable, or only the output if the cable is too short.

<span class=cmdDialog>Inputs only</span>
Creates only labels on inputs.  If the cable connects 2 inputs, both ends of the cable will be labelled.  If the cable connects 2 outputs, neither end will be labelled.

<span class=cmdDialog>Outputs only</span>
Creates only labels on outputs.  If the cable connects 2 outputs, both ends of the cable will be labelled.  If the cable connects 2 inputs, neither end will be labelled.

---
### Select a cable to which you'd like to apply the current label.
![[Labels.png|FloatRight]]Upon accepting the settings in the Labels dialog by clicking <span class=cmdDialogButton>OK</span>, you can start labelling cables.

<span class=cmdPrompt>Select the cable to label - (L103): or [Skip/End]&lt;End>:</span>
Select a [[Functional Cable|Cable]] to label.
If you select a cable which doesn't currently have labels associated with it, the cable will be labelled with label blocks at either end of the cable.
The tool will automatically increment the label number, according to the Override Mode setting from the dialog.
The labels will be placed on the layer "AVG_Wire_ID_Text".

<span class=cmdPrompt>Skip</span>
Skip the number being shown in the prompt.  This will increment the label number, according to the Override Mode setting from the dialog.

<span class=cmdPrompt>End</span>
End the [[Labels Command|Labels]] command.  Pressing <span class=keyboardKey>Enter</span> has the same effect.	

---
## Things you should NEVER do with the labels

- Never delete one label without deleting it's sibling, if there is one.
- Never copy labels onto other cables.  Those cables won't recognize their labelled-ness unless they are directly labelled.
- Never move a label independent of the cable it was labelling.  Move them together if you ever do.

---
### Things you probably want to do with the labels

- [[CLs command|Change]] the contents of labels one at a time.
- [[ListLabels Command|List]] the labels that are found in the current drawing.
- [[LabelBalance Command|Balance]] cables that only have one label.
- [[FindUnlabeledCables Command|Find]] unlabelled cables.
- [[DumpLabels Command|Dump]] labels to an excel spreadsheet, for brady label printing.
