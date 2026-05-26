---
type: AutoCADCommand
commandName: LCDManage
blurb: LCDManager
aliases:
  - LCDManage
tags:
  - AutoCADCommand
  - unreviewed
cmdAliases: 
categories:
  - Planning
dwgtypes:
  - "[[AV-600 - Detail]]"
---
# LCDManage
LCDManager

---
## Select LCD and Mount
![[LCDMan-Selector.png]]
	<dl>
		<dt><span class=cmdDialog>Displays</span></dt>
		<dd>Select the desired display in this listbox.
		The selection is managed with the LCD management dialog.
		</dd>
		<dd>
			Upon selecting a display, the "Mounts" selection will update to only show the mounts which are compatible with the display, using the following criteria:
			
				- The display and mount must have at least 1 (one) VESA pattern in common.
				- The display must weigh less than the mount's weight capacity.
			
		</dd>

		<dt><span class=cmdDialog>Mounts</span></dt>
		<dd>Select the desired mount to go with the desired display.
		The selection is managed with the Mount management dialog.
		</dd>

		 <dt><span class=cmdDialog>Search</span></dt>
		 <dd>Specify a search string. There is a separate search field for displays and for mounts, and they operate independently</dd>

			<dt><span class=cmdDialogButton>Part Manager</span></dt>
			<dd>Launch the [[PartsManager Command|PartManager]] dialog, allowing you to edit or create new parts</dd>

		<dt><span class=cmdDialogButton>OK</span></dt>
		<dd>Accept the current selection, and proceed to detail creation.</dd>

		<dt><span class=cmdDialogButton>Cancel</span></dt>
		<dd>Exit the command, don't create a detail.</dd>
	</dl>

---
## Specify elevation settings
![[LCDManage-SettingsDialog.png]]

	Settings for what to include and where are input in the "LCD Elevation Settings" dialog:
	
	<dl>
		<dt><span class=cmdDialog>LCD Mounting Height</span></dt>
		<dd>Specify the mounting height for the display in the edit box.  
		Select what part of the display this dimension is to.</dd>
		
		<dt><span class=cmdDialog>Camera</span></dt>
		<dd>Select a camera from a list of options, or "None".
		Specify the mounting location relative to the display.</dd>
		
		<dt><span class=cmdDialog>Boxes</span></dt>
		<dd>Allows you to add boxes to the elevation drawing.
			<dl>
				<dt><span class=cmdDialog>Box Height</span></dt>
				<dd>Specify the box height in the edit box, or select "LCD Center" to place the boxes centered on the display.</dd>
				
				<dt><span class=cmdDialog>Type</span> & <span class=cmdDialog>Size</span></dt>
				<dd>Select the type and size of box to add to the elevation.</dd>
				
				<dt><span class=cmdDialogButton>Add</span></dt>
				<dd>Add a box, as currently specified in the drop-downs, to the elevation drawing.</dd>
				
				<dt><span class=cmdDialogButton>Delete</span></dt>
				<dd>Delete the currently selected box item from the list</dd>
			</dl>
		</dd>
		
		
		<dt><span class=cmdDialog>Blocking</span></dt>
		<dd>Allows you to add 5/8" plywood blocking to the elevation drawing.
			<dl>
				<dt><span class=cmdDialog>Use</span></dt>
				<dd>Toggles the use of the blocking</dd>
				
				<dt><span class=cmdDialog>% of Screen Size</span></dt>
				<dd>Defines the size of the blocking, as a percentage of the screen size.</dd>
			</dl>
		</dd>
	</dl>




---
## LCD detail creation
![[LCDManage-Results.png]]
Upon accepting a display and a mount, you will be asked to place it in modelspace:
	<dl>
		<dt><span class=cmdPrompt>Pick the center of the display:</span></dt>
		<dd>Specify the desired center of the display.</dd>
	</dl>



The [[LCDManage Command|LCDManage]] command will search for blocks,
and if it finds them, it will use them.
Otherwise, the tool will create the geometry based upon the display and mount settings.
	<dl>
		<dt>Display blocks</dt>
		<dd>Stored in "...\\Engineering Cad Standards\\Blocks\\LCD Elevations\\Displays\\"</dd>
		<dd>
			<dl>
				<dt>Front View</dt>
				<dd>Named "AVG_DISP_D_MANU~MODEL_FRONT"</dd>
				<dd>Origin is at the VESA center of the display.</dd>

				<dt>Side View</dt>
				<dd>Named "AVG_DISP_D_MANU~MODEL_SIDE"</dd>
				<dd>Origin is at the VESA center height, along the back/right edge of the side view.</dd>
			</dl>
		</dd>

		<dt>Mount blocks</dt>
		<dd>Stored in "...\\Engineering Cad Standards\\Blocks\\LCD Elevations\\Mounts\\"</dd>
		<dd>
			<dl>
				<dt>Front View</dt>
				<dd>Named "AVG_DISP_M_MANU~MODEL_FRONT"</dd>
				<dd>Origin is at the VESA center of the mount.</dd>

				<dt>Side View</dt>
				<dd>Named  "AVG_DISP_D_MANU~MODEL_SIDE"</dd>
				<dd>Origin is at the VESA center height, along the front/left edge of the mount.</dd>
			</dl>
		</dd>
	</dl>


