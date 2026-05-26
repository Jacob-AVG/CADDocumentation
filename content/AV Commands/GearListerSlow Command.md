---
type: AutoCADCommand
commandName: GearListerSlow
blurb: Export a GearList (Slower)
aliases: 
tags:
  - AutoCADCommand
cmdAliases: 
categories: 
dwgtypes:
  - "[[AV-300 - Functional]]"
---
# GearListerSlow
`= this.blurb ` ^42d1a7

## Command Flow

```plantuml
:Ensure output settings;
:GetExportInfoFromDialog (What to export?);
:Get a selection from Equipment and Accessories;
:Reduce the selection for partial blocks;
:Analyze Frame locations;
:Gather LocationBoxes;
:Cycle selectionset, get gear information;
:Store gearList in ModelSpace;
:Prep for output;
:Store that in Modelspace too;
:Export the prepped data to Excel;
```

^20fba2

## Problems with this command
- Uses [[null - 2024-09-18]], and possibly zooming around on the screen to different frames, this is slow
- This command performs functions toward similar goals laid out in [[CompleteFunctionalScan]], but not with the completeness, some of the functionality of [[GearListerForIP Command|GearListerForIP]] is more robust
- Misses some components in a functional drawing




# Old Documentation
Old Documentation follows:
## Use
	[[GearLister command|GearLister]] exports a list of functional gear components, and their location information, from a functional drawing to an excel spreadsheet file.
	


## Procedure
- [[#Choose which properties you want exported]]
- [[#Select the gear whose information you want exported]]
- [[#Handle the exported data]]


### Choose which properties you want exported
A dialog will be displayed.
#### The GearLister export dialog
![[GearLister-Dialog.png|FloatRight]]<span class=cmdDialog>Project</span>
Supply a project name here.  The project name will be used in the header of the generated excel file.
By default, this value will be extracted from the values set by [[SetProject Command|SetProject]]. ^d9cf84

<span class=cmdDialog>File Type</span>
Supply a "File Type" here.  The file type will be used in the header of the generated excel file.
By default, this value will be "Gear List".

<span class=cmdDialog>Export Mode</span>
Select the desired export mode.  This controls the results from having multiples of the same component in the same location.

<span class=cmdDialog>1 Row per Component</span>
For each functional component selected, a row will be generated in the excel spreadsheet.

<span class=cmdDialog>Counts</span>
If there are multiple instances of a given functional component in the same location,
a single row will be generated with an additional "Count" column listing the number of components.

<span class=cmdDialog>Export Properties</span>
Contains a number of checkboxes. 
Each checkbox represents a property of a functional component, or it's location.

<span class=cmdDialog>Device Type</span>
The device type is extracted from the nearest device block.
See [[#Device Blocks]] below.

<span class=cmdDialog>Device ID</span>
The device ID is extracted from the nearest device block.
See [[#Device Blocks]] below.


<span class=cmdDialog>Combined</span>
The device type and ID can be combined into a single field in the output.
Check this box to combine the type and ID.


<span class=cmdDialog>Manufacturer</span>
The manufacturer is extracted from the functional gear block.
See [[#Functional Blocks]] below.


<span class=cmdDialog>Model</span>
The model is extracted from the functional gear block.
See [[#Functional Blocks]] below.


<span class=cmdDialog>Description</span>
The description is extracted from the functional gear block.
See [[#Functional Blocks]] below.


<span class=cmdDialog>ID</span>
The ID is extracted from the functional gear block.
See [[#Functional Blocks]] below.


<span class=cmdDialog>IP</span>
The IP is extracted from the functional gear block.
See [[#Functional Blocks]] below.


<span class=cmdDialog>Room Name</span>
The room name is extracted from frames.
See [[#Frames]] below.


<span class=cmdDialog>Room Number</span>
The room name is extracted from frames.
See [[#Frames]] below.

<span class=cmdDialog>Location</span>
The location is extracted from Location boxes.
See [[#Location Boxes]] below.


<span class=cmdDialog>Dwg Number</span>
The dwg number is extracted from frames.
See [[#Frames]] below.



<span class=cmdDialogButton>OK</span>
Accept the current properties selection, and proceed to 
[[#Select the gear whose information you want exported|Selection]]


<span class=cmdDialogButton>Cancel</span>
Exit the [[GearLister Command|GearLister]] command.

---
### Select the gear whose information you want exported
Select the functional components whose information you want to export.
Your selection will be automatically filtered to only include functional components.

---
### Handle the exported data
Once you've made your selections and pressed <span class=cmdDialogButton>OK</span>, the tool will process the drawing for a moment.
Eventually, AutoCAD will export the gear list to an excel spreadsheet.
All used cells will be formatted as "text" to ensure proper display of device IDs.
Each column will also have a filter applied to it, to facilitate navigation of the data.
You should save this file to your project directory.
		
		![[GearLister-Results.png|Full]]

---

