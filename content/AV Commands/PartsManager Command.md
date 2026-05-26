---
type: AutoCADCommand
commandName: PartsManager
blurb: PartsManager
aliases: []
tags: [Parts,unreviewed]
cmdAliases: 
categories: [Parts]
dwgtypes: 
  - "[[Any Drawing]]"
---

# PartsManager Command
---

![[PartsManagerDialog.png]]
This dialog is the main landing point for creating and editing --> Parts <--


# Browsing
## Search
The list of available selectable prats is always limited based upon the contents of the search field. Only parts whose combined Manufacturer, Model, and Description contain the search field will be displayed.

## Manufacturer
The list of manufacturers of parts that match the current search field. Selecting a manufacturer will update the list of models.

## Model
The list of models that match the current search field. Selecting a model will set it as current, displaying that part's information in the Part Information section


# Part Information
## General
This is general information about the part, and how it is defined. This information will be disabled for any selection interface and will be used directly for creating the part as an accessory.

### Manufacturer
The selected part's manufacturer name. At this time on this dialog, the manufacturer name is fixed.

### Model
The selected part's model name. At this time on this dialog, the model name of a part is fixed.

### Description
A short description of the part. This will appear in many selection interfaces, and in GearLister.

### Notes
Notes about the part that don't belong somewhere else in the part information


## Physical
Information about the physical properties of the part.

### Width
The width of the part, as seen from the front
### Height
The height of the part
### Depth
The depth of the part.

The basic size properties of the part will be used for generic part placement.
All linear dimension style properties are stored with their unit, so the user will provide a dimension along with the units. 
- 12mm
- 1'4-1/2"
- 5 yards
If units are not provided, the system will assume you are providing the value in inches.
All tools that make use of these linear dimensions will know to scale the value appropriately for the drawing in which it is being placed.

### Weight
The weight of the part. This is used within [[LCDManage Command|LCDManage]] for the display weight and may be used in generic weight tabulating functions

All weight properties are stored with their unit, so the user will provide a value along with the units:
- 1200g
- 14kg
- 800lbs
If units are not provided, the system will assume you are providing the value in grams.
All tools that make use of the weight properties will know to scale the value appropriately for the drawing in which it is being placed.


## Rack-y stuff
### Is Rack
Check this box if the part you are defining is an equipment rack.

### Is Rack Mountable
Check this box if the part you are defining is natively rack-mountable. Checking the 'Is Rack Mountable' box will disable basic height and width properties, as this part is meant to be mounted into a rack. Provide the part's size information through the rack-mount size info

### Rack Width
Most parts are 'Full Width'. The logic of what to do with other values has not been fully explored or implemented at this time.

### Rack Units
The available rack units in the rack, or the height of the rack-mountable part.

### Rack Style
Meant to classify different rack parts into styles. Like the Middle Atlantic 'BGR', 'ERK', etc.

### Usable Depth
The usable depth of the Rack part

## Display / Mount
This section, due to overlap between display and mount information, is used for both types of part
### Is a Display
Check this box if the part being defined represents a mountable display
### Is a Mount
Check this box if the part being defined represents a display mount
### VESA Sizes
Lists the VESA sizes of the given part. This may be only one size if it's a display, but is likely to be many more if it's a mount

### Vesa Size
Enter the desired VESA size(s) that you want to add to the part. You may provide sizes in a couple of ways:
- 200x200 - A single size
- 200x200-800x800 - A range of sizes

### Delete VESA Size
Remove the currently selected VESA size from the list
### Add VESA Size
Adds the currently provided VESA size or range to the list of VESA Sizes

### VESA Offset (display only)
Provide a linear dimension that represents the distance from the center of the display to the center of the VESA pattern. Positive means that the VESA center is higher than the center of the display.

### Weight Capacity (Mount only)
Provide a weight value that represents the maximum capacity of the mount.


## Spec Sheet
FUTURE
This will allow the user to specify a spec sheet that represents the part.
FUTURE

## Power
### Wall Power (Idle)
### Wall Power (Typical)
### Wall Power (Max)
Provide a value in Watts.

### Heat (Idle)
### Heat (Typical)
### Heat (Max)
Provide a heat value in BTUs


## PoE Budget
### PoE Supply
Represents the amount of power (in Watts) that this part can provide over Power over Ethernet

### PoE Draw
Represents the amount of power (in Watts) that this part will consume over Power over Ethernet

## Blocks
There are a variety of blocks that will be collected into the part information. They represent the part in various contexts. Most of them are for FUTURE

### Func
The name of the functional block that represents the current part.
There is some allowance for creating a new part from here, though at this time, it runs a more experimental branch of code.


# Saving Changes
Whenever changes have been made to a part definition, the 'Save Changes' and 'Discard Changes' buttons will be activated. 'Save Changes' must be clicked to save any changes. 'Just Close' will only close the dialog without any saving.

# Using Parts
Parts are used in a number of ways:
- Create just part information from [[NewPart Command|NewPart]]
- Create functional gear block along with parts with [[MakeGear Command|MakeGear]] / [[PutGear Command|PutGear]]
- Update functional gear blocks with [[SwapGear Command|SwapGear]] / [[PushGear Command|PushGear]] / [[PullGear Command|PullGear]]
- Create rack drawing with [[MakeRack Command|MakeRack]] / [[PutRackGear Command|PutRackGear]]
- Calculate power and heat load of groups of parts with [[PowerAndHeatLoadCalculator Command|PowerAndHeatLoadCalculator]]
