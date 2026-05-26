---
type: AutoCADCommand
commandName: ObjectMass
blurb: Get a 3d Solid's mass, given a selected material
aliases:
  - ObjectMass
tags:
  - AutoCADCommand
  - unreviewed
cmdAliases:
  - OMass
  - OM
categories:
  - ObjectAnalysis
dwgtypes:
  - "[[AV-600 - Detail]]"
---
# ObjectMass
Get a 3d Solid's mass, given a selected material



## The ObjectMass dialog
![[ObjectMass-Dialog.png|FloatRight]]

	<dl>
		<dt><span class=cmdDialog>Units</span></dt>
		<dd>Changes the units being used for the calculations.
		<dl>
			<dt><span class=cmdDialog>Imperial</span></dt>
			<dd>Assumes that the drawing's base unit is the Inch.</dd>
			<dd>Density is stored in lbs/ft&#179;.</dd>
			<dd>Weight is calculated in lbs.</dd>

			<dt><span class=cmdDialog>Metric</span></dt>
			<dd>Assumes that the drawing's base unit is the Millimeter.</dd>
			<dd>Density is stored in kg/m&#179;.</dd>
			<dd>Weight is calculated in kg.</dd>
		</dl>
		</dd>

		<dt><span class=cmdDialog>Material</span></dt>
		<dd>
			<dl>
				<dt><span class=cmdDialog>Category</span></dt>
				<dd>Select the category of material.</dd>

				<dt><span class=cmdDialog>Material</span></dt>
				<dd>Select the specific material type.</dd>

				<dt><span class=cmdDialog>Density</span></dt>
				<dd>The selected material's density will be displayed here.</dd>
			</dl>
		</dd>

		<dt><span class=cmdDialog>Objects</span></dt>
		<dd>
			<dl>
				<dt><span class=cmdDialogButton>Select</span></dt>
				<dd>Clicking this will send you out to modelspace,
				in order to select 1 or more 3dSolids to analyze.</dd>

				<dt><span class=cmdDialog>Volume</span></dt>
				<dd>The selected object's combined volume will be displayed here.</dd>

				<dt><span class=cmdDialog>Mass</span></dt>
				<dd>The selected object's combined mass will be displayed here.</dd>
			</dl>
		</dd>

		<dt><span class=cmdDialogButton>Close</span></dt>
		<dd>Close the ObjectMass dialog.</dd>
	</dl>
