---
type: AutoCADCommand
commandName: RoomSpecificFunctionals
blurb: Create room-specific functionals as driven by a spreadsheet
aliases:
  - RoomSpecificFunctionals
tags:
  - AutoCADCommand
  - unreviewed
cmdAliases: 
categories:
  - Cleanup
  - Conversion
  - Consultant
dwgtypes:
  - "[[AV-300 - Functional]]"
---
# RoomSpecificFunctionals
Create room-specific functionals as driven by a spreadsheet



The RBC Waterpark project included hundreds of small rooms, each of them being 1 of 11 different room types.
It was specified that we needed to generate a separate functional drawing for each individual room.
This sounded like a lot of work, so I took the following steps:


	- Created the functional drawing "AV-300 Functionals.dwg".
	This drawing is home to all of the functional drawings for all room types.
	

	![[RoomSpecificFunctionals-TemplateLayoutTabs.png|FloatRight]]
	- Created another drawing file called "AV-300 Functionals - Individual Rooms.dwg".
	In this drawing, I XRefed the main functional drawing,
	and created what I called my "template layouts",
	one for each room type, focused on that room type's functional drawing.
	The "xx" at the start and end of each layout name makes them easier to find and delete later.
	

	![[RoomSpecificFunctionals-RoomSpreadsheet.png|FloatRight]]
	- Obtained a list of all the rooms in the project.
	Stored it in an Excel spreadsheet, in the same folder as the drawings.

	
	- Created a list of each room type, the original drawing to use, and their description, in AutoLISP.
	This information will be used later to pull everything together.
	
	![[RoomSpecificFunctionals-RoomAssociationsInLisp.png|Full]]

	- <a href="http://www.Aligned Vision Group.com/_internal/autocad/images/Typing-Furious.gif">Coding.<a>
	- <a href="http://www.Aligned Vision Group.com/_internal/autocad/images/Typing-Fire.gif">Coding..<a>
	- <a href="http://www.Aligned Vision Group.com/_internal/autocad/images/Typing-FaceSmash.gif">Coding...<a>




![[RoomSpecificFunctionals-RoomSelectDialog.png|FloatRight]]

Now there's a tool, called [[RoomSpecificFunctionals Command|RoomSpecificFunctionals]].
I open up the " - Individual Rooms.dwg" file, and save it as a specific floor.
I can run [[RoomSpecificFunctionals Command|RoomSpecificFunctionals]],
and it will display the room selector dialog.
I can select multiple rooms, and press <span class=cmdDialogButton>OK</span>, and the required layouts will be created from the templates.


{{note(text:Perhaps this command could be used on other similar project made of typical rooms.
The only part that would really need to change would be the room/name associations,
but they could fairly easily be moved to a separate sheet in the Excel document.)}}

{{note(text:Upon trying to run [[RoomSpecificFunctionals Command|RoomSpecificFunctionals]] for the third time,
it crashed.  When I tracked down the error, it was suddenly having trouble dealing with the data from Excel,
so I went looking into the Excel file, and it had changed.
Project Management had taken seen this room types file, and decided it would be useful, and made changes.
This broke my code.  Either agree with PM about the format of the file, or don't tell them about it.)}}

{{note(text:Typical rooms barely ever stay typical.  Just saying...)}}
