---
tags:
  - AutoCAD/LISP/Standards
type: CADSystemConcept
---

# What?
Dialog Control Language is the standard base manner of creating dialogs of any complexity in AutoCAD/AutoLISP. Basic dialogs are available for getting confirmation to continue through a button, or a single value. Anything more than that must be designed.

## Text Based
DCL dialogs are defined by text in .dcl files. Every element must be typed in, though it does allows for the re-use of tiles across dialogs.


# How to Use Them
- [[#Create the Dialog]]
- [[#Create a Function to Display the Dialog]]
## Create the Dialog
The dialog is created in the LISP IDE, and is composed of plaintext. It's written in 'Dialog control language', which is something like an object definition that something further up the line expands out into a proper dialog. 
```DCL
CYCLABELS : dialog {
	label = "Cyclic Labels";
	: row {
		: column {
			: toggle {
				key = "Toggle:EmptyLabels";
				label = "Empty labels";
			}
			CYCLABELINFO;
		}
		: column {
			LABELCREATION;
			BUBBLEMODE;
		}
	}

	ok_cancel;
}
```

Here, we see a dialog called CYCLABELS being defined.  It uses a toggle labelled "Empty labels", and it has a key "Toggle:EmptyLabels". 

'Key' is vital in DCL, as it's the only way the LISP code is able to address tiles on the dialog. Any tile on a DCL dialog that needs to be controlled or read by the code *MUST* have a unique key applied.

Partway through the dialog definition, we can see ```CYCLABELINFO```, ```LABELCREATION```, and ```BUBBLEMODE```. This shows the use of custom tiles that are defined elsewhere in the file. It's possible for preset tiles to be used across .dcl files, but that is something I never figured out.

Here's the definition of ```LABELCREATION```:
```DCL
LABELCREATION : boxed_radio_column {
	key = "RadioGroup:LabCreate";
	label = "Label Creation";
	alignment = centered;
	width = 12;

	: radio_button {
		key = "CREATEBOTH";
		label = "Both (where allowed)";
	}
	: radio_button {
		key = "CREATEIN";
		label = "Inputs only";
	}
	: radio_button {
		key = "CREATEOUT";
		label = "Outputs only";
	}
}
```
This tile is used in other dialogs, and that makes it easier to reuse things.

At the bottom of the dialog definition is the line ```ok_cancel```. This generates the standard two buttons at the bottom. Other preset tiles exist with different arrangements of buttons.

## Create a Function to Display the Dialog
Handling the DCL dialog isn't terribly difficult, but it must be done carefully. Early-on, I developed a standard where I would [[Pass Objects to Dialogs]]. The keys provided in the .dcl file afforded me convenient keys to use in the object.

```LISP
(GenDCLLoader DCLFileName DialogName DCLCtrlList)
```

```DCLCtrlList``` is a list of tile keys, the default value to display on that tile, and a function to call when that tile is changed. It is composed as a list of assocpairs, and run through ```GenDCL:CategorizeTileInfo```, which preps it for ```GenDCLLoader```.


# What's Wrong with Basic DCL?
- Must be defined in text
- They don't allow for so much runtime changes as [[OpenDCL]]
- Not as many useful tiles available for use

# So Why do I Still Use Them?
- Because they work
	- Don't mess with things that already work. Some tools still use Basic DCL because the tool hasn't had sufficient need for change to have me re-write the code to use a different dialog
- They can be generated at runtime.
	- Panel Management, for example, is done through dialogs that are generated at runtime.
		- Panel is analyzed for it's contents and composition
		- A .dcl file is generated to represent the connectors on the panel
		- The .dcl file is loaded as if it were a static file and displayed using the [[#Create a Function to Display the Dialog|standard basic DCL dialog function method]]