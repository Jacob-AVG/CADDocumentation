---
type: AutoCADCommand
commandName: MakeCardFrame
blurb: Create a cardframe-style functional block
aliases:
  - MakeCardFrame
tags:
  - AutoCADCommand
  - unreviewed
cmdAliases:
  - CFMake
categories:
  - CardFrame
dwgtypes:
  - "[[AV-300 - Functional]]"
---
# MakeCardFrame
Create a cardframe-style functional block



Allows for the creation of various cardframe-based functional gear blocks.
## Procedure
[[MakeCardFrame Command|MakeCardFrame]] follows the same procedure, regardless of which frame type you select:

- Select a frame style.
- Select a specific frame product.
- Configure the frame with cards.
- Place the cardframe into the drawing.


## Select a frame style
![[MakeCardFrameDialog1.png|FloatRight]]
Select a frame style from the list:

	- Extron AAP
	- Corning Fiber Patch
	- Biamp Tesira
	- Biamp Audiaflex
	- Crestron DM Matrix
	- Extron XTP
	- AMX DGX
	- AMX HydraPort
	- QSC Q-Sys
	- BSS Soundweb




## Select a specific frame product
![[MakeCardFrame-FrameSelect-Tesira.png|FloatRight]]
Select and configure the selected frame.  Some systems provide more options than others, but the concept is identical across all types.
Some of the frame selector dialogs will include 2 sections, "Config Needed", and "PutGear".
Any of the devices listed in the "PutGear" section are in fact basic [[MakeGear Command|functional blocks]], and clicking on the button will launch [[PutGear Command|PutGear]] with that device selected.

![[MakeCardFrame-FrameSelect-AAP.png|FloatLeft]]
The Extron AAP selector functions just a litte differently.
Instead of simply selecting the frame by clicking a button, you must specify the type, model, and style.
There were simply too many options to do it the same as the others.
The Extron AAP selector contains AAP frames made by other manufacturers, not only Extron.


## Configure the frame with cards.
Now you must specify what cards go where in the frame.  There are 2 different ways of doing this:

- ![[MakeCardFrame-CardSelect-Tesira.png|FloatRight]]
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
	
	


## Place the cardframe block into the drawing
![[MakeCardFramePlace.png|FloatRight]]
Upon accepting the selection of cards, specify the location in the drawing where the cardframe should go.
The cardframe block will be named "MANU ~ MODEL Frame #", where MANU is the manufacturer, MODEL is the cardframe name, and # is an auto-incremented number.
Each consecutive cardframe created of a given type will get the next number.

The block will be placed on the layer "AVG_Equipment".
In addition to the cards specified in the Configurator dialog, each cardframe gets created with a number of fixed connectors.
These connectors represent the connectors that are built into the frame.
With DM, XTP, DGX, Q-SYS, and Soundweb, the block can be created with split left and right audio connectors.
By default, stereo connections are created as a single visible connector.
All functional blocks are created with two attributes, "IP" and "ID", which are positioned beneath the block.  These can be used for any purpose.

{{note(text:Cardframe blocks are not [[PushGear Command|pushed]] to the library, and aren't available through [[PutGear Command|PutGear]].)}}

## Things you probably want to do with the cardframes


- [[CardFrameEdit Command|Edit]] the cardframe to change the cards.
- [[CardFrameClone Command|Clone]] the cardframe to make a new one identical to the first.
- [[CFPartial Command|Split]] the cardframe visually into 2 or more blocks so that it can fit on the page.

