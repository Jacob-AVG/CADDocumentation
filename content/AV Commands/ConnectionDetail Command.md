---
type: AutoCADCommand
commandName: ConnectionDetail
blurb: Select connectors from a central database, create connection detail geometry
aliases:
  - ConnectionDetail
tags:
  - AutoCADCommand
  - unreviewed
cmdAliases:
  - CONNDTL
categories: 
dwgtypes:
  - "[[AV-300 - Functional]]"
---
# ConnectionDetail
Select connectors from a central database, create connection detail geometry



## The Device Chooser dialog
![[ConnectionDetail-DialogStart.png|FloatRight]]
The first dialog which appears is to be used to select two components' ports which you want to connect.
<dl>
	<dt><span class=cmdDialogButton>Select</span></dt>
	<dd>Select a port from a component in the connection detail database.</dd>

	<dt><span class=cmdDialogButton>Okay</span></dt>
	<dd>Accept the selected components, and place the detail into a functional drawing.</dd>
	
	<dt><span class=cmdDialogButton>Cancel</span></dt>
	<dd>Exit the dialog, don't make a connection detail drawing.</dd>
</dl>



## The Device Selector Dialog
![[ConnectionDetail-DevSelect-Dialog.png|FloatRight]]

<dl>
	<dt><span class=cmdDialogButton>Select From Dwg</span></dt>
	<dd>Allows you to select a functional gear block, and it's information will be used in the fields below.</dd>

	<dt><span class=cmdDialog>Manufacturer</span></dt>
	<dd>Select an existing manufacturer from the drop-down, or specify one that doesn't yet exist in the edit box.</dd>

	<dt><span class=cmdDialog>Model</span></dt>
	<dd>Select an existing model from the drop-down, or specify one that doesn't yet exist in the edit box.</dd>

	<dt><span class=cmdDialog>Port</span></dt>
	<dd>Select an existing port from the drop-down.</dd>

	<dt><span class=cmdDialogButton>New Port</span></dt>
	<dd>Create a new port for the current Model and Manufacturer.  This will send you to the Port Editor dialog.</dd>

	<dt><span class=cmdDialogButton>Edit Port</span></dt>
	<dd>Edit the currently selected port.  This will send you to the Port Editor dialog.</dd>

	<dt><span class=cmdDialogButton>Delete Port</span></dt>
	<dd>Delete the currently selected port.</dd>

	<dt><span class=cmdDialogButton>OK</span></dt>
	<dd>Accept the currently selected port, and apply it to the Device Chooser dialog.</dd>

	<dt><span class=cmdDialogButton>Cancel</span></dt>
	<dd>Discard any changes, and return to the Device Chooser dialog.</dd>
</dl>



## The Port Editor dialog
![[ConnectionDetail-Dev-PortName.png|FloatLeft]]
![[ConnectionDetail-Dev-PortEditor.png|FloatRight]]
If creating a new port, you will be asked to name the port.  The port name must be unique across a given component.
Every port is made up of one or more connector.  Each connector is made up of one or more pins.

<dl>
	<dt><span class=cmdDialog>Connector</span></dt>
	<dl>
		<dt><span class=cmdDialogButton>Add</span></dt>
		<dd>Adds a new connector to the current port.</dd>

		<dt><span class=cmdDialogButton>Delete</span></dt>
		<dd>Deletes the currently selected connector from the current port.</dd>
	</dl>

	<dt><span class=cmdDialog>Pins</span></dt>
	<dl>
		<dt><span class=cmdDialogButton>Add</span></dt>
		<dd>Adds a new pin to the currently selected connector.</dd>

		<dt><span class=cmdDialogButton>Edit</span></dt>
		<dd>Edit the currently selected pin.</dd>

		<dt><span class=cmdDialogButton>Delete</span></dt>
		<dd>Delete the currently selected pin.</dd>
	</dl>
</dl>


## Detail Creation
![[ConnectionDetail-Results.png|FloatRight]]
Upon clicking <span class=cmdDialogButton>Okay</span> on the Device Chooser dialog,
You will be asked to place the detail.
Once the detail is placed, you will have to add more wiring.
A single wire will have been placed as part of the detail, copy it, or at least use its layer when drawing wires.
Overything which is created with [[ConnectionDetail Command|ConnectionDetail]] is simple AutoCAD objects which can be altered however is necessary.
