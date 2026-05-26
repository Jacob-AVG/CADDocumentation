---
type: AutoCADCommand
commandName: ChangeRackSettings
blurb: Change rack visibility settings
aliases:
  - ChangeRackSettings
tags:
  - AutoCADCommand
  - unreviewed
cmdAliases: 
categories:
  - Rack
dwgtypes:
  - "[[AV-400 - Rack]]"
---
# ChangeRackSettings
Change rack visibility settings

---
## Procedure

	
		- Select a rack created from [[MakeRack command|MakeRack]]
		- Set the rack's settings and labels
	


## Set the rack's settings and labels
![[ChangeRackSettings - Dialog.png|FloatRight]]
Set the visibility settings for the specific rack you are creating
	<dl>
		<dt><span class=cmdDialog>Labels Above Rack</span>
		<dd>Select from the following pieces of information to create as labels above the rack:
			
				- The rack block's name
				- The rack's product name from Middle Atlantic
				- The rack's height
			
		</dd>


		<dt><span class=cmdDialog>RUGuides</span></dt>
		<dd>Guide lines can be created along with the rack block to facilitate placement of gear.
		The lines can also be labelled with the RU position.</dd>
		<dd><span class=cmdDialog>Show</span> will create the objects on a non-plot layer.</dd>
		<dd><span class=cmdDialog>Plot</span> will create the objects on a plotting layer.</dd>

		
		<dt><span class=cmdDialog>Opening Direction</span></dt>
		<dd>Some racks are hinged, their opening direction can be set here.</dd>

		
		<dt><span class=cmdDialog>Labels Below Rack</span>
		<dd>Select from the following pieces of information to create as labels below the rack:
			
				- The rack block's name
				- The rack's product name from Middle Atlantic
				- The rack's height
			
		</dd>
		
		<dt><span class=cmdDialog>Plinth</span></dt>
		<dd>You may want to have a plinth beneath your rack.  Specify that here.
			<dl>
				<dt><span class=cmdDialog>Use Plinth</span></dt>
				<dd>Checking this box toggles the use of a plinth on the current rack.</dd>
			
				<dt><span class=cmdDialog>Height</span></dt>
				<dd>Select the desired plinth height.  The value is in Inches.</dd>
			</dl>
			
			If you have previously used [[PutRackGear command|PutRackGear]] to place gear in this rack, changing the plinth height will cause that gear to shift up or down to maintain it's location in the rack.
			Elements you have manually placed will need to be manually maintained.
		</dd>
		
		<dt><span class=cmdDialog>Person</span></dt>
		<dd>Check this box to include a 2D person in elevation to the left of the rack.</dd>
		
		<dt><span class=cmdDialog>Rear Mounting</span></dt>
		<dd>Check this box to enable rear mounting in this rack.  
		If rear mounting is active, the rack will be drawn with an additional "Rear Mounting" section, 
		and constrained rack gear placement will use the rear RU positions as legal options.
		</dd>
	</dl>



## Things you probably want to do with the rack drawing


	- [[PutRackGear command|Put gear]] into the rack
	- [[RKPower command|Create power distribution]] in the rack
	- [[RackLister command|List]] the gear in a rack

