---
type: AutoCADCommand
commandName: RiggingStack3d
blurb: Place a rigging stack using 2 point selection in 3d
aliases:
  - RiggingStack3d
tags:
  - AutoCADCommand
  - unreviewed
cmdAliases: 
categories:
  - Mechanical
dwgtypes:
  - "[[AV-600 - Detail]]"
---
# RiggingStack3d
Place a rigging stack using 2 point selection in 3d



Define and place a stack of rigging components,
selecting from shackle, link, turnbuckle, and sling.
Then place them in modelspace by selecting 2 3d points which represent the end points of the stack.

## Procedure

	
		- Define the rigging stack in dialog.
		- Place the rigging stack into space.
	


## Define the rigging stack in dialog
![[RiggingStack3d-Dialog.png|FloatRight]]
You are selecting and configuring items on the left, and placing them into the stack on the right.
You are going to be building the stack from either the bottom or the top, to the other.
	<dl>
		<dt><span class=cmdDialog>Input</span></dt>
		<dd>

	  		<dl>
	  			<dt><span class=cmdDialog>Item Type</span></dt>
	  			<dd>Select the item type from the following:
	  				
	  					- Shackle
	  					- Turnbuckle
	  					- Sling
	  					- Link
	  				
	  				The selected item type will change the operation of the rest of the input side:
	  				<dl>
						
						![[RiggingStack-Dialog-Shackle.png|FloatRight]]
	  					<dt>Shackle</dt>
	  					<dd>
							<dl>
								<dt><span class=cmdDialog>Style:</span></dt>
								<dd>Select either Anchor or Chain.</dd>

								<dt><span class=cmdDialog>Size:</span></dt>
								<dd>Select the size from the drop-down.
								This size represents the cross-sectional diameter of the shackle.</dd>

								<dt><span class=cmdDialog>Pin Up:</span></dt>
								<dd>The pin end of the shackle is either at the bottom, or the top.
								Set the pin orientation here.
								</dd>
							</dl>
	  					</dd>

	  					
	  					![[RiggingStack-Dialog-Turnbuckle.png|FloatRight]]
	  					<dt>Turnbuckle</dt>
	  					<dd>
	  						<dl>
								<dt><span class=cmdDialog>Thread Diam:</span></dt>
								<dd>Select the thread diameter from the drop-down.</dd>

								<dt><span class=cmdDialog>Take-Up</span></dt>
								<dd>The take-up is the amount of variation available on this turnbuckle.
								Select the take-up from the drop-down.</dd>

								<dt><span class=cmdDialog>Twist</span></dt>
								<dd>A turnbuckle could have it's ends twisted relative to each other.
								If you would like this, check the box here.</dd>
							</dl>
	  					</dd>

	  					
						![[RiggingStack-Dialog-Sling.png|FloatRight]]
	  					<dt>Sling</dt>
	  					<dd>
							<dl>
								<dt><span class=cmdDialog>Wire Rope Diameter:</span></dt>
								<dd>Select the wire rope diameter from the drop-down.</dd>

								<dt><span class=cmdDialog>Upper Termination</span> & <span class=cmdDialog>Lower Termination</span></dt>
								<dd>Specify the upper and lower termination.
								Select from the following:
									
										- Thimble
										- Open Socket
										- Closed Socket
									
								</dd>
								
								<dt><span class=cmdDialog>Sling Length</span></dt>
								<dd>Specify the total length of the sling, in inches.
								If this field is left empty, the sling is considered to be a wildcard length,
								and it's length will be set during placement, based upon the target length
								</dd>

								<dt><span class=cmdDialog>Twist</span></dt>
								<dd>A sling could have it's ends twisted relative to each other.
								If you would like this, check the box here.</dd>
							</dl>
	  					</dd>
	  					
	  					
	  					![[RiggingStack-Dialog-Link.png|FloatRight]]
	  					<dt>Link</dt>
	  					<dd>
							<dl>
								<dt><span class=cmdDialog>Style:</span></dt>
								<dd>Select from Oval or Pear style link.</dd>

								<dt><span class=cmdDialog>Size:</span></dt>
								<dd>Select the size from the drop-down.
								This size represents the cross-sectional diameter of the link.</dd>

								<dt><span class=cmdDialog>Fat End Up:</span></dt>
								<dd>If you are placing a Pear style link,
								one end is fatter than the other.
								Set the fat/skinny orientation here.
								</dd>
							</dl>
	  					</dd>
	  					
	  				</dl>
	  			</dd>

	  			
	  			
	  			![[RiggingStack-Dialog.png|FloatRight]]

	  			<dt><span class=cmdDialog>Build Direction</span></dt>
	  			<dd>Select the direction in which you would like to build the stack.
	  			You can select from the following:
	  			
	  				- Top-Down
	  				- Bottom-Up
	  			
	  			The build direction controls at which end the current component will be added to the stack.</dd>

	  			<dt><span class=cmdDialogButton>Add To Stack</span></dt>
	  			<dd>Adds the currently configured component from the "Input" side into the stack.
	  			The stack will be re-generated to show any changes that are necessary to the stack.</dd>
	  		</dl>
	  	</dd>


	  	<dt><span class=cmdDialogButton>Get Span</span></dt>
	  	<dd>Click this button to define the span which will be covered with the current stack.
	  	You will be asked to select a starting and ending point.
	  	These are both 3d points in modelspace.
	  	Once a span has been defined, it's length will be shown below,
	  	and the <span class=cmdDialogButton>OK</span> button will be activated.</dd>

	  	<dt><span class=cmdDialog>Target Length:</span></dt>
	  	<dd>Once a span has been defined, it's length will be shown here.
	  	</dd>

	  	<dt><span class=cmdDialog>Stack</span></dt>
	  	<dd>Displays the current contents of the stack.</dd>

	  	<dt><span class=cmdDialogButton>Delete</span></dt>
	  	<dd>Remove the currently selected component from the rigging stack.</dd>

	  	<dt><span class=cmdDialogButton>Clear</span></dt>
	  	<dd>Delete all components from the rigging stack.</dd>

	  	<dt><span class=cmdDialog>Starting Orientation:</span></dt>
	  	<dd>Defines whether the first component in the stack is flat, or on end.
	  	The component orientation will cascade through the stack whenever a change is made.</dd>


	  	<dt><span class=cmdDialog>Current Length:</span></dt>
	  	<dd>Reports on the current combined length of all components in the stack.
	  	Wildcard sling length is ignored for this number.</dd>

	  	<dt><span class=cmdDialog>Length Remaining</span></dt>
	  	<dd>Reports on the difference between the current length, and the target length.</dd>

	  	<dt><span class=cmdDialogButton>OK</span></dt>
	  	<dd>Accept the current stack configuration, and place it in modelspace.
	  	This button will not be active until a span has been defined.</dd>

	  	<dt><span class=cmdDialogButton>Cancel</span></dt>
	  	<dd>Exit the command, place no rigging stack.</dd>
	</dl>




## Place the rigging stack into space
![[RiggingStack-Results.png|FloatRight]]
Place the rigging stack into modelspace.
The "Node" snap mode will be activated in order to facilitate alignment with other rigging components.

The individual components of the rigging stack will be placed as blocks.  They can be moved, copied, rotated, etc, as needed.

{{note(text:You are placing the rigging components as if you are looking at the front of a rigging situation.
You will need to adjust your view so that is the case and works.
Some forms of UCS manipulation will not play well with the rigging [[Put* command|Put*]] commands,
if you stick to "View" -> "3d View" -> "Top"/"Right"/etc, you should be okay.)}}


## Other Rigging/Mech Commands

	
		- [[MechCount command|MechCount]], for counting mechanical stuff
		- [[PutShackle command|PutShackle]]
		- [[PutLink command|PutLink]]
		- [[PutSling command|PutSling]]
		- [[PutTurnbuckle command|PutTurnbuckle]]
		- [[RiggingStack command|RiggingStack]]
		- [[MechMember command|MechMember]]
		- [[BoltPutter command|BoltPutter]]
	
