---
type: AutoCADCommand
commandName: PConfig
blurb: Allow a user to completely configure a panel
aliases:
  - PConfig
tags:
  - AutoCADCommand
  - unreviewed
cmdAliases: 
categories:
  - Panel
  - Detail
dwgtypes:
  - "[[AV-500 - Panel]]"
---
# PConfig
Allow a user to completely configure a panel



{{note(text:All panel commands must be run from a drawing started from the "AVG PANEL MAKER.dwt" file.)}}
Panels are just hunks of metal until they have connectors.
[[PConfig Command|PConfig]] allows you to specify a connector for each slot on the panel.

## Procedure

	
		- Select the panel to be configured
		- If this is a box panel, and there are custom connectors,
		you must now specify what class of connectors you want to configure
		- Specify what connector you would like, in the PConfig dialog
	


## Select class of connectors
![[PConfig-Dialog-BasicOrCustom.png|FloatRight]]
Due to the way in which connectors and custom connectors are managed,
it would have been very difficult to include both types on a single dialog.
If the selected panel contains any custom connectors, you will need to tell the tool which class of connectors you want to configure.
Click the <span class=cmdDialogButton>Basic</span> button to configure the basic connectors,
click the <span class=cmdDialogButton>Custom</span> button to configure the custom connectors.



## The PConfig dialog
![[PConfig-Dialog.png|FloatRight]]

	<dl>
		<dt>Connector drop-down</dt>
		<dd>Each connector slot will be represented by a drop-down list.
		Use each slot's drop-down to select the desired connector for that slot.
		The selection will be filtered to only show the connectors which are compatible with the slot's hole.
		</dd>

		<dt><span class=cmdDialog>Cascade</span></dt>
		<dd>If this is checked, setting a connector will cause the same connector to be set in the next slot, all the way down the panel.
		If you previously set one of the connectors later in the panel, the cascade will only flow until it hits that connector.
		Cascade is the easiest way of changing all connectors in the panel at once.
		</dd>

		<dt><span class=cmdDialogButton>New Connector</span></dt>
		<dd>Clicking this button will launch the New Connector dialog.
		A new connector type provided there will show up in the drop-downs, and can be applied to any slot it is compatible with.
		When created in the block, the new connector will only display as text.
		New connector blocks must be added manually to the template file.
		</dd>

		<dt><span class=cmdDialogButton>OK</span></dt>
		<dd>Accept the current configuration, and apply it to the previously selected panel.</dd>

		<dt><span class=cmdDialogButton>Cancel</span></dt>
		<dd>Discard any changes made, don't apply the configuration to the previously selected panel.</dd>
	</dl>



## New Connector dialog
![[PConfig-Dialog-NewConnector.png|FloatRight]]

	<dl>
		<dt><span class=cmdDialog>Conn. Style</span></dt>
		<dd>Select the connector style in this drop-down.
		The new connector will be added to this style's list, and will be available on all connector slots which are of the same style.
		</dd>

		<dt><span class=cmdDialog>Connector:</span></dt>
		<dd>Provide the name of the new connector in this field.
		It's probably a good idea to keep this short, likely under 8 characters, as any longer and it's probably going to exceed the confines of the connector.
		</dd>

		<dt><span class=cmdDialogButton>OK</span></dt>
		<dd>Accept the new connector settings, add the new connector to the connector style list, and have it available in [[PConfig command|PConfig]] later.</dd>

		<dt><span class=cmdDialogButton>Cancel</span></dt>
		<dd>Exit the new connector dialog without adding a new connector.</dd>
	</dl>



## Results
![[PConfig-Results.png|FloatRight]]
Upon accepting the new panel configuration, the existing panel block will be updated to reflect the changes.


## Things you probably want to do with the panel

	- [[Protate command|Rotate]] the panel (custom box panels only)
	- [[AddCustomConnector command|Add custom connectors]] to the panel (custom box panels only)
	- [[PConnMove command|Move connectors]] on the panel (custom box panels only)
	- [[PConnRotate command|Rotate connectors]] on the panel (custom box panels only)
	- [[PConnDelete command|Delete connectors]] from the panel (custom box panels only)
	- [[PClone command|Clone]] the panel to create a duplicate
	- [[PRename command|Rename]] the panel
	- [[PPLabel command|Label the panel]]
	- [[PCLabel command|Label connectors]] on the panel
	- [[PLink command|Create links]] between connectors
	- [[PClear command|Delete all engraving]] from the panel
	- [[PLaser command|Prep the panel]] for engraving
