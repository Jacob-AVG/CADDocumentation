---
type: AutoCADCommand
commandName: CardFrameEdit
blurb: Edit a cardframe-style functional block
aliases:
  - CardFrameEdit
tags:
  - AutoCADCommand
  - unreviewed
cmdAliases:
  - CFEdit
categories:
  - CardFrame
dwgtypes:
  - "[[AV-300 - Functional]]"
---
# CardFrameEdit
Edit a cardframe-style functional block



Allows for the editing of existing cardframe-based functional gear blocks.
## Procedure
[[CardFrameEdit Command|CardFrameEdit]] follows the same procedure, regardless of which frame type you select:

- <span class=cmdPrompt>Select the card frame you would like to edit:</span> - Select a cardframe block.
- Configure the frame with cards.



## Configure the frame with cards
![[MakeCardFrame-CardSelect-Tesira.png|FloatRight]]
Now you must specify what cards go where in the frame.  There are 2 different ways of doing this:

- 
	Select the card type, and add it to the frame.  Works for the following frames:
	
	- Extron AAP
	- Corning Fiber Patch
	- Biamp Tesira
	- Biamp AudiaFlex
	- AMX HydraPort
	
	There are certain rules about what cards are allowed to go in what order, and this dialog takes care of all that thinking.
	The Extron AAP card selector has slightly more options, as the cards are categorized by type and style.
	
	
- ![[MakeCardFrame-CardSelect-DM.png|FloatRight]]
	Select the card type for each specific slot.  Works for the following frames:
	
	- Crestron DM Matrix
	- Extron XTP
	- AMX DGX
	- QSC Q-Sys
	- BSS Soundweb
	
	Except for Input/Output differences, any card is allowed to go in any slot in these frames.
	<dl>
		<dt><span class=cmdDialog>Cascade</span></dt>
		<dd>If this is checked, setting a card will cause the same card to be set in the next slot,
		all the way down the column.
		If you previously set one of the cards later in the column, the cascade will only flow until it hits that slot.
		Cascade is the easiest way of changing a large number of cards at once.
		</dd>
	</dl>
	
	


Upon clicking <span class=cmdDialogButton>OK</span> in the configurator dialog, the selected cardframe block, all other instances of the same block, and [[CFPartial Command|partials]] will be updated with the new card configuration.

{{note(text:Cardframe blocks are not [[PushGear Command|pushed]] to the library, and aren't available through [[PutGear Command|PutGear]].)}}

## Things you probably want to do with the cardframes


- [[CardFrameClone Command|Clone]] the cardframe to make a new one identical to the first.
- [[CFPartial Command|Split]] the cardframe visually into 2 or more blocks so that it can fit on the page.

