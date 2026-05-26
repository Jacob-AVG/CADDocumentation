---
type: AutoCADCommand
commandName: PanelManager
blurb: Display a modeless dialog with panel launching buttons
aliases:
  - PanelManager
tags:
  - AutoCADCommand
  - unreviewed
cmdAliases: 
categories:
  - Panel
dwgtypes:
  - "[[AV-500 - Panel]]"
---
# PanelManager
Display a modeless dialog with panel launching buttons



{{note(text:All panel commands must be run from a drawing started from the "AVG PANEL MAKER.dwt" file.)}}
![[PanelManager-Dialog.png|FloatRight]]
Displays a floating dialog that contains buttons which launch the {{categoryLink(category:Panel)}} commands.
Click any of the follwing buttons to get to the panel command:
	<dl>
		<dt>{{button(text:New Panel</dt>
		<dd>{{cmdDesc(cmdName:PNew)}}</dd>

		<dt>{{button(text:Configure Panel</dt>
		<dd>{{cmdDesc(cmdName:PConfig)}}</dd>

		<dt>{{button(text:Rotate Panel</dt>
		<dd>{{cmdDesc(cmdName:Protate)}}</dd>

		<dt>{{button(text:Add Custom Conn.</dt>
		<dd>{{cmdDesc(cmdName:AddCustomConnector)}}</dd>
		
		<dt>{{button(text:Move Connectors</dt>
		<dd>{{cmdDesc(cmdName:PConnMove)}}</dd>

		<dt>{{button(text:Rotate Connectors</dt>
		<dd>{{cmdDesc(cmdName:PConnRotate)}}</dd>

		<dt>{{button(text:Delete Connectors</dt>
		<dd>{{cmdDesc(cmdName:PConnDelete)}}</dd>

		<dt>{{button(text:Clone Panel</dt>
		<dd>{{cmdDesc(cmdName:PClone)}}</dd>

		<dt>{{button(text:Rename Panel</dt>
		<dd>{{cmdDesc(cmdName:PRename)}}</dd>

		<dt>{{button(text:Label Panel</dt>
		<dd>{{cmdDesc(cmdName:PPLabel)}}</dd>

		<dt>{{button(text:Label Connectors</dt>
		<dd>{{cmdDesc(cmdName:PCLabel)}}</dd>

		<dt>{{button(text:Create Links</dt>
		<dd>{{cmdDesc(cmdName:PLink)}}</dd>

		<dt>{{button(text:Clear Engraving</dt>
		<dd>{{cmdDesc(cmdName:PClear)}}</dd>

		<dt>{{button(text:Prep for Laser</dt>
		<dd>{{cmdDesc(cmdName:PLaser)}}</dd>
	</dl>
