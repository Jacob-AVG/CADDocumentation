---
type: CADSystemConcept
---
## Commands require Error Traps
All commands ended up using [[Autolisp Error Trap]],  or at least, that was the intent. But typing all of the common error trap setup code became tiresome, so I developed the [[InitErr]] and [[Reset]] functions.


## Usage
The original intent was that you would always have [[InitErr]] at the start of a command, accompanied by a call to [[Reset]] at the end:

```LISP
(defun C:DoACoolThing ()
	(initerr)
	...
	(DoABunchOfCoolThings)
	...
	(reset)
)
```

Now, this functionality is wrapped up in [[TrappedCommand]], [[TrappedReportedCommand]], and [[TrappedReportedMenuCommand]], so setting up a proper [[Command Registration]] will take care of this.


## Function
InitErr does the following:
- Checks if the user is authorized
	- If not, it tells the user and exits immediately
- Stores the error trap in **\*TEMPERR\***
- Sets up **\*AVErrTrap\*** as the current Error Trap
- Turns off **\#CommandUseOverride\#**, which should mean this command is able to be tracked
- Sets up something to do with right-click menus, **\#AV:RCM\#**
- Runs **GetAVVariables**, which will be replaced by [[Everything as a Function]]
- Runs **ConversionUpdates**
- Drops an undo Mark

