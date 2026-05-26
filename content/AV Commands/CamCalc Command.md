---
type: AutoCADCommand
commandName: CamCalc
blurb: Calculate camera coverage or something else camera related
aliases:
  - CamCalc
tags:
  - AutoCADCommand
  - unreviewed
cmdAliases: 
categories:
  - Planning
dwgtypes:
  - "[[AV-100 - Floorplan]]"
---
# CamCalc
Calculate camera coverage or something else camera related



## Procedure
![[CamCalc-Dialog.png|FloatRight]]

<dl>
	<dt><span class=cmdDialog>Narrow</span> & <span class=cmdDialog>Wide</span></dt>
	<dd>Provide both a narrow and wide angle.
	These are the viewing angles of the camera.</dd>

	<dt><span class=cmdDialogButton>OK</span></dt>
	<dd>to accept the angles.</dd>

	<dt><span class=cmdPrompt>Specify the location of the camera:</span></dt>
	<dd>Specify the camera's location.</dd>

	<dt><span class=cmdPrompt>Specify the distance to the viewer (and angle):</span></dt>
	<dd>Specify the subject's location.</dd>
</dl>



![[CamCalc-Results.png|FloatRight]]
The viewcones will be created as polylines on the layers "AVG_Plan_ViewCone_Wide" & "AVG_Plan_ViewCone_Narrow".
