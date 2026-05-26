---
type: AutoCADCommand
commandName: DeviceManager
blurb: Manage devices for a project
aliases:
  - DeviceManager
tags:
  - AutoCADCommand
cmdAliases:
  - "DevMan"
  - "DevPerson"
categories:
  - DevMan
dwgtypes:
  - "[[Any Drawing]]"
---
# DeviceManager
Manage devices for a project

---
## Procedure
[[DeviceManager Command|DeviceManager]] manages the details and requirements for all devices across a project.
These details are edited in a series of dialogs.

- For each device you want to define,
	- Add the device from [[#The Device Manager dialog]] 
	- Set the device information in [[#The Device Details dialog]], which can include the following:
		- Changing conduit info in [[#The Conduit Info dialog]] 
		- Set power requirements in [[#The Power Selector dialog]] 
		- Set comm requirements in [[#The Comm Selector dialog]] 
	- Set devices footnotes in [[#The Devices Footnote editor]]

---
## The Device Manager dialog
![[DeviceManager-Dialog-Main.png|FloatRight]]Displays all [[DeviceManager Command|DeviceManager]] device definitions, and allows you to edit any single definition.

<span class=cmdDialog>Devices</span>
>Displays a list of all current device definition for the current project.

<span class=cmdDialog>Device Info</span>
>Displays the device information for the device currently selected in the <span class=cmdDialog>Devices</span> listbox.

<span class=cmdDialogButton>Add</span>
>Add a new device to the device listings.
>Launches [[#The Device Details dialog]]

<span class=cmdDialogButton>Delete</span>
>Deletes the device currently selected in the <span class=cmdDialog>Devices</span> listbox.

<span class=cmdDialogButton>Up</span>
>Move the currently selected device up in the list.

<span class=cmdDialogButton>Down</span>
>Move the currently selected device down in the list.

<span class=cmdDialogButton>Sort Devices</span>
>Sort the device list by device type

<span class=cmdDialogButton>Import Listings</span>
>Import device listings from another project's AV-000 drawing file.
>Launches [[#The Device Cloning dialog]], as if the user clicked <span class=cmdDialogButton>From Another Drawing</span>.

<span class=cmdDialogButton>FootNotes</span>
>Edit the footnotes for the device legend table.
>Launches [[#The Devices Footnote editor]].


<span class=cmdDialogButton>Edit Listing</span>
>Edit the currently selected device's device information.
>Launches [[#The Device Details dialog]].

<span class=cmdDialogButton>OK</span>
>Accept the changes made to the device definitions, and save them back to the AV-000 drawing.
>If you are currently in the AV-000 drawing, you will need to manually save the drawing after making changes.
>An alert is displayed to encourage you to remember.

<span class=cmdDialogButton>Cancel</span>
>Exit the command, discard all changes made to the device definitions, don't save them back to the AV-000 drawing.


---
## The Device Details dialog
![[DeviceManager-Dialog-DeviceDetails.png|Full]] #todo update this dialog screenshot
Displays the complete details for a single device type, and allows you to edit any property.

---
### Device Info 
<span class=cmdDialog>Device Name</span>
> Specify a name for the device.  This is a short name, just enough to differentiate between the devices.

>[!CAUTION] #AutoCAD/LISP/Bug Where does this appear?

---
#### Block Info
<span class=cmdDialog>Tag:</span>
>Provide a short tag for the device type.
>This tag will be applied to the top half of the device block.
>This tag should be short (less than 6 characters), and must be unique among device types in this project.

<span class=cmdDialog>Block Type</span>
>This is where you select the type of block to use:
>- <span class=cmdDialog>Device</span>Most devices will be this type. This device will use a hexagonal device block.
>- <span class=cmdDialog>Ceiling Speaker</span>Use this for ceiling speaker devices. This device will use a circular device block.
>- <span class=cmdDialog>Wall Speaker</span>Use this for wall speaker devices. This device will use a rectangular device block.

---
#### Conduit Info
This displays a list box which details the conduit information for the current device.

<span class=cmdDialogButton>Edit Conduit Info</span>
>Edit the conduit complements for the current device. Launches [[#The Conduit Info dialog]].

---
#### Power Info
This displays a list box which details the power information for the current device.

<span class=cmdDialogButton>Edit Power Info</span>
>Edit the power complements for the current device. Launches [[#The Power Selector dialog]].

<span class=cmdDialog>Load (W)</span>
>Supply a load for the device, in Watts.  This represents the total load for all components at the device. The load will appear in the A/V device index.
---
#### Comm Info
>This displays a list box which details the comm information for the current device.

<span class=cmdDialogButton>Edit Comm Info</span>
>Edit the comm complements for the current device. Launches [[#The Comm Selector dialog]] 
---
#### Physical Requirements
This defines the physical requirements on-site for the device.
<span class=cmdDialog>BackBox</span>
>Supply the name/type of backbox required for this device.
#Todo Add the preset button

<span class=cmdDialog>Mounting Height</span>
>Supply the mounting height for the device. Depending on how the mounting height is provided, it will be handled differently during legend creation:
>>- Any simple numerical string will have "MM A.F.F." added to the end.
>>- Any simple numerical string + "MM" will have "A.F.F" added to the end.
>>- Otherwise, the height string will be left alone.

---
#### Description 
Provide a more thorough description of the device, also any extra notes about the device.

---
### Cloning
<span class=cmdDialogButton>Clone Another Listing</span>
>Allows you to copy another device's information into this device's. Launches [[#The Device Cloning dialog]].

---
### Other Standard Buttons
<span class=cmdDialogButton>Save Listing</span>
>Save the changes you made to this device's information, and return to [[#The Device Manager dialog]]. Saving a listing only changes it in this editing session.  Cancelling from the main dialog will discard these changes.

<span class=cmdDialogButton>Delete Listing</span>
>Delete the current device's information from the list of devices, and return to [[#The Device Manager dialog]]. Deleting a listing only deletes it in this editing session.  Cancelling from the main dialog will discard these changes.

<span class=cmdDialogButton>Cancel</span>
>Exit from this dialog.
>Discard all changes, and return to [[#The Device Manager dialog]].


---
## The Conduit Info dialog
Allows you to add or remove conduits and cables from the current device type.
![[DeviceManager-Dialog-ConduitInfo.png|FloatRight]]

<span class=cmdDialog>Conduits</span>
>Displays the list of conduits and their cables.
>Conduits may be selected here.

<span class=cmdDialogButton>Add</span>
>Add a new conduit to the current device.
>Launches the [[#The Conduit Fill dialog|conduit fill dialog]] with an empty conduit.

<span class=cmdDialogButton>Edit</span>
>Edit the currently selected conduit.
>Launches the [[#The Conduit Fill dialog|conduit fill dialog]] with the selected conduit's contents.

<span class=cmdDialogButton>Delete</span>
>Delete the currently selected conduit.

<span class=cmdDialogButton>Clone from another Device</span>
>Clone a conduit from another device's conduit information.
>Launches the [[#The Conduit Cloning dialog|conduit cloning dialog]].

<span class=cmdDialogButton>OK</span>
>Accept the changes made to the device's conduit list, store them back to the current device's info, and return to the [[#The Device Details dialog|device details]].

<span class=cmdDialogButton>Cancel</span>
>Discard any changes to the device's conduit list, and return to the [[#The Device Details dialog|device details dialog]].

---
## The Conduit Fill dialog			
Allows you to add or remove cables, and set the conduit size, of a specific conduit for a device type.
#todo This looks a lot like the functionality of the [[ConduitFill Command|basic ConduitFill]] command, this looks like [[Unify ConduitFill]], also share this information in some way
![[DeviceManager-Dialog-ConduitFill.png|FloatRight]]

<span class=cmdDialog>Cable Types</span>
>Lists all available cable types.

<span class=cmdDialogButton>+</span> & <span class=cmdDialogButton>+ Plenum</span>					
>Adds 1 of the currently selected cable type to the "Conduit Contents" list. If the selected cable type is available in plenum, the <span class=cmdDialogButton>+ Plenum</span> button will be available.

<span class=cmdDialog>Conduit Contents</span>				
>Lists the contents of the current conduit.

<span class=cmdDialogButton>-</span>			
>Remove 1 of the currently selected cable type from the "Conduit Contents" list.

<span class=cmdDialogButton>Clear</span>				
>Empty the "Conduit Contents" list.

<span class=cmdDialog>System</span>
>It may be necessary to define conduits as belonging to "Systems", allowing the contractor who is pulling the cable to group cable by systems to reduce the number of conduits used.
>If you provide a system in the edit box, it will appear as part of the [[Conduit Label|conduit labels that will be generated later]].

<span class=cmdDialog>Conduit Size</span>				
>Once you are satisfied with the contents and settings, select your desired conduit size by clicking on the specific size button.
>As you add cables to the current conduit, the fill ratios will update next to the buttons, and buttons will become deactivated as they become too full.

<span class=cmdDialogButton>Cancel</span>				
>Discard any changes made to the conduit, and return to the [[#The Conduit Info dialog|conduit info dialog]].

---
## The Conduit Cloning dialog			
>Displays the list of devices in the current project, and allows you to select a conduit from a device to clone it into the current device.
![[DeviceManager-Dialog-ConduitCloning.png|FloatRight]]

<span class=cmdDialog>Devices</span>
>Displays a list of all devices in the current project.

<span class=cmdDialog>Conduit Info</span>			
>Displays the list of conduits and their contents for the currently selected device.

<span class=cmdDialogButton>OK</span>				
>Clone the currently selected conduit into the current device.
>Return to the [[#The Conduit Info dialog|conduit info dialog]]

<span class=cmdDialogButton>Cancel</span>				
>Return to the [[#The Conduit Info dialog|conduit info dialog]] without cloning any conduits.

---
## The Power Selector dialog
![[DeviceManager-Dialog-PowerSelector.png|FloatRight]]Allows you to specify power requirements for the current device.

<span class=cmdDialog>Power</span>				
>Displays the list of available power requirements.
>Provide a count for each individual option.
>You can use the <span class=cmdDialogButton>+</span> & <span class=cmdDialogButton>-</span> to increment or decrement the count for any individual item.

<span class=cmdDialogButton>OK</span>				
>Accept the changes, update the device with the new power settings, and return to the [[#The Device Details dialog|device details dialog]].

<span class=cmdDialogButton>Cancel</span>				
>Discard any changes, and return to the [[#The Device Details dialog|device details dialog]].

---
## The Comm Selector dialog			
![[DeviceManager-Dialog-CommSelector.png|FloatRight]]Allows you to specify comm requirements for the current device.

<span class=cmdDialog>Comm</span>
>Displays the list of available comm requirements. Provide a count for each individual option. You can use the <span class=cmdDialogButton>+</span> & <span class=cmdDialogButton>-</span> to increment or decrement the count for any individual item.

<span class=cmdDialogButton>OK</span>
>Accept the changes, update the device with the new comm settings, and return to the [[#The Device Details dialog|device details dialog]].

<span class=cmdDialogButton>Cancel</span>
>Discard any changes, and return to the [[#The Device Details dialog|device details dialog]].

---
## The Device Cloning dialog
![[DeviceManager-Dialog-DeviceCloning.png|FloatRight]]Displayed when importing devices from another drawing, or cloning individual device information within a single drawing.

<span class=cmdDialog>Devices</span>
>Displays a list of all current device definitions in the current drawing, or from another drawing.


<span class=cmdDialog>Device Info</span>
>Displays the device information for the device currently selected in the <span class=cmdDialog>Devices</span> listbox.


<span class=cmdDialogButton>From Another Drawing</span>
>Clicking this button will display a file selection dialog.
>Select another AV-000 drawing file containing device definitions, and that drawing's device definitions will be dumped into the <span class=cmdDialog>Devices</span> listbox.



<span class=cmdDialogButton>OK</span>
>Importing
>>Copy the selected devices into the current drawing's device definitions, and return to the main [[#The Device Manager dialog|DeviceManager dialog]].
>
>Individual Cloning
>>Copy the selected device's information into the current device's information, and return to the [[#The Device Details dialog|device details dilaog.

<span class=cmdDialogButton>Cancel</span>				
>Discard any changes, and return to the main [[#The Device Manager dialog|DeviceManager dialog]], or the [[#The Device Details dialog|device details dialog]].

---
## The Devices Footnote editor			
It may be desired to add footnotes to the device legend.
These footnotes will be created beneath the table during [[UpdateLegends Command|UpdateLegends]].
![[DeviceManager-Dialog-DeviceFootnoteEditor.png|FloatRight]]

<span class=cmdDialog>FootNotes</span>
>Displays a list of all footnotes in the current drawing.

<span class=cmdDialogButton>Up</span>
>Move the currently selected footnote up in the list.

<span class=cmdDialogButton>Down</span>
>Move the currently selected footnote down in the list.

<span class=cmdDialogButton>Add</span>
>Add a new footnote to the list.
>Launches the [[#The Device Footnote editor device footnote editor]] blank.

<span class=cmdDialogButton>Edit</span>
>Edit the currently selected footnote. Launches the [[#The Device Footnote editor|device footnote editor]] with the current footnote's information.

<span class=cmdDialogButton>Delete</span>
>Delete the currently selected footnote from the list.

<span class=cmdDialogButton>OK</span>
>Save any changes to the footnotes, and return to the main [[#The Device Manager dialog|device manager dialog]].


<span class=cmdDialogButton>Cancel</span>				
>Discard any changes to the footnotes, and return to the main [[#The Device Manager dialog|DeviceManager dialog]].


---
## The Device Footnote editor			
Individual footnotes are edited here.
![[DeviceManager-Dialog-FootnoteEditor.png|FloatRight]]

<span class=cmdDialog>Number:</span>
>Each footnote is composed of a "Number" and a "Note".
>The "Number" is an index by which this note can be refered to in individual device notes.

<span class=cmdDialog>Note:</span>
>Each footnote is composed of a "Number" and a "Note".
>The "Note" is the wordy bit that says things.

<span class=cmdDialogButton>OK</span>
>Save any changes to the footnote, and return to the [[#The Devices Footnote editor|devices footnote editor]].

<span class=cmdDialogButton>Cancel</span>
>Discard any changes to the footnote, and return to the [[#The Devices Footnote editor|devices footnote editor]].


---
# Commands that use DeviceManager definitions		

`= this.file.mtime`

The following commands utilize the [[DeviceManager Command|DeviceManager]] definitions,
and cannot be run unless there are device definitions in the project's [[AV-000 - General]] drawing:

- [[PutDevice Command|PutDevice]] ![[PutDevice Command#^5f2ed0]]
- [[SpkrPlan Command|SpkrPlan]] ![[SpkrPlan Command#^10441f]]
- [[UpdateDevices Command|UpdateDevices]] ![[UpdateDevices Command#^92cc5e]]
- [[ChangeDeviceSettings Command|ChangeDeviceSettings]] ![[ChangeDeviceSettings Command#^cbcf2c]]
- [[MakeRiserFromFloorplans Command|MakeRiserFromFloorplans]] ![[MakeRiserFromFloorplans Command#^a6a913]]
- [[ConduitFillFromDev Command|ConduitFillFromDev]] ![[ConduitFillFromDev Command#^a7dd3e]]
- [[UpdateConduitLabels Command|UpdateConduitLabels]] ![[UpdateConduitLabels Command#^2245b6]]
- [[ChangeConduitLabelSettings Command|ChangeConduitLabelSettings]] ![[ChangeConduitLabelSettings Command#^75b299]]
- [[UpdateLegends Command|UpdateLegends]] ![[UpdateLegends Command#^b63c41]]
- [[DevTable Command|DevTable]] ![[DevTable Command#^146717]]
---