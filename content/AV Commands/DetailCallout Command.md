---
type: AutoCADCommand
commandName: DetailCallout
blurb: Create a detail callout
aliases: [DetailCallout]
tags: [AutoCADCommand,unreviewed]
cmdAliases: 
  - "DCallout"
categories: [Detail]
dwgtypes: 
  - "[[Any Drawing]]"
---
# DetailCallout
Create a detail callout



## Use
		![[DCallout-Results.png|FloatRight]]
		It is occasionally necessary to point to some component on a drawing,
		and indicate that there is a detail drawing of that component.
		The standard detail callout is a divided circle with a leader.
		The attribute in the top half of the circle represents a detail number or ID,
		the lower attribute represents the drawing number where the detail can be found.



## Procedure
		
			
				- {{headerLink(text:Provide the tag and drawing number of the detail|id:dcalldlg)}}.
				- {{headerLink(text:Draw a leader and place the detail callout block|id:dcalldraw)}}.
				- {{headerLink(text:Deal with the created detail callout|id:dcalldeal)}}.
			
		

		{{note(text:[[SetDrawingScaleType command|SetDrawingScaleType]] will be automatically run if needed at the start of the command.)}}

		### Provide the tag and drawing number of the detail
				![[DCallout-Dialog.png|FloatRight]]

				<span class=cmdDialog>Detail #</span>Provide the ID of the specific detail that you are calling out.
							It does not need to be only numbers, it may be any characters.
							There is no means of checking the detail number against specific details,
							and there is no means of ensuring no duplicate tags.  Take care.
							
				

				<span class=cmdDialog>DWG #</span>Provide the drawing number where the detail can be found.
				

				<span class=cmdDialog>OK</span>Accept the current settings,
					and proceed to {{headerLink(text:draw the leader|id:dcalldraw)}}
				

				<span class=cmdDialogButton>Cancel</span>Exit [[DetailCallout command|DetailCallout]] without creating a leader.
				
					
		

		### Draw a leader and place the detail callout block
				You will now be tasked with drawing the leader.

				<span class=cmdPrompt>Start point: </span>Select the starting point for the leader.
							This will be the location of the arrow head.
				

				<span class=cmdPrompt>Specify the next point or [End/Undo]<End>: </span>Keep selecting points until you are satisfied with the placement.
								If the second point is too close to the first, the arrow may not appear.
								Pressing <span class=keyboardKey>Escape</span> at any time will end the command and delete the leader under construction.
								

								<span class=cmdPrompt>End</span>This will end point selection.
												Pressing <span class=keyboardKey>Enter</span> will cause this.
								

								<span class=cmdPrompt>Undo</span>Undo the previous point selection.
								

								Once you end the point selection, your detail callout should be complete.
				
		

		### Deal with the created detail callout
				Some things that you should know about the newly created detail callout:
				
					- The tag and drawing number may be changed after the callout is created.
						Simply double-click on the text, and the attribute editor will be displayed.
						
					- The detail callout is a multi-leader with the block connected to it.
						
							- If you move the callout block, the leader will stay connected.

							![[DCallout-MLeaderEditButtons.png|FloatRight]]
							
							- More leader arrows may be added or removed from the leader,
								using the built-in command [[MLeaderEdit command|MLeaderEdit]],
								whose buttons can be found on the [[MLeader command|MLeader]] toolbar.
								
							![[DCallout-Resultsx2.png|FloatRight]]
						
					
				
		
