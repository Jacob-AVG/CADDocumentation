---
type: CADSystemConcept
tags:
  - AutoCAD/LISP/Rules
---

## But Why?
Every statement in AutoLISP returns a value.  There is no Void function type, so all functions are designed to return a value, even if that value is nil.  There is some kind of exception to this, which is when there is an error.  In the case of an error, the function stack does not return anything up the chain, so the following would be true:
```LISP
(setq value 12)

!value -> returns 12

(setq value (/ 4 0)) -> 'returns' an error, but not really...because
!value -> returns 12
```

Normally, if I make a variable inside of a function, and declare the variable in the variables list, the variable will not be leaky, and will be properly scoped:
```LISP
(defun ComplexMaths (BaseNum / InterimNum1)
	(setq InterimNum1 (* BaseNum 12))
	(/ InterimNum1 82.4)
)
```
In this case, the variable InterimNum1 doesn't necessarily exist outside of the ```ComplexMaths``` function, however if something HAD assigned a value to a variable called InterimNum1 outside of ```ComplexMaths```, then when the function ends, the original value of InterimNum1 would persist.

```LISP
(setq InterimNum 12.3)
-- returns 12.3

(setq MathedNum (ComplexMaths 4))
-- returns 0.58252427189446602

!InterimNum
-- returns 12.3
```



Over many years of untrained development, I created a number of super-global variables, to be used throughout the codebase.  An example of this is the \#Origin2d\# variable.  The idea of this was that, instead of having to provide the entire list, or string, or value when I need it, in this case:
```(list 0 0 0)``` instead I can type ```#Origin2d#```

This value must be set up at startup, so there is a large function, ```GetAVVariables``` that sets up all of the global variables at startup, it was called by acadDoc.lsp, which loads into every drawing session.

With a (possibly faulty) understanding that assigning a variable consumes memory space, I realized that these variables *ought* be reset when the function completes. So I moved a call to ```GetAVVariables``` into the ```initerr``` function, and added a new function, ```ClearAVVariables```, which is called in the ```reset``` function, which runs at the end of every command, or when the error trap is called.

So now, the super-global variables are only available after ```GetAVVariables``` and are cleared after ```reset``` eliminating the need to scope any of these variables inside of any functions.

### Runtime Concerns
But this is not perfect.  Every time that ```GetAVVariables``` is called will take some time to run, the specific amount of time dependent on the variables being assigned and the values being used for that.  This isn't a huge problem, if we actually need the value, but most of the AVVariables are meant to be used in only a handful of places around the system.  For example, the cable type information was originally loaded at startup because it was read and loaded into memory through ```GetAVVariables```.  This would happen at the start of any command, which was slowing down the system.  Instead of doing it this way, I created a function call by the same name that returned the list. Then I went through the codebase and replaced the variable with calls to the function.

### Batch Processing Concerns
There are also instances when it isn't as convenient to run absolutely every function with the assumption the error trap is in place, or that [[InitErr]] has been run first. Some batch processing routines, for example, want to not have to run through the error trap first. In fact, once these 'variable' values are removed from [[InitErr]] it is revealed that there is little reason for running [[InitErr]] in a lot of cases.


## Process for Replacing
In general, the process of fixing global variables is as follows:
- Identify the variable that should be replaced, e.g. Func:Term:StripWid
- Create a function definition that reproduces the functionality of the variable
- Find ALL instances of the variable name throughout the codebase
- Replace each instance of the variable with a call to the function.
- Test to ensure the functionality is maintained.


Once a variable has been replaced by a function, I gain a large amount of control over the system.

---
## CableType Example
Originally, the cable type information was in a global variable that was meant to be loaded before trying to operate on it.
- A GetCableTypes function must be called in Initerr, or otherwise at the start of a command.
- \#AV:CableTypeInformation\# can be accessed, and its items within can be accessed through a number of functions.

Instead of this, there is now a function called ```(CableTypeInformation)``` that returns the values of the cable types. When this function is first launched, it will access the xml file and read and translate the data into a convenient format.  Then it will store that information into a global variable, and the next time you request ```(CableTypeInformation)```, you will get that cached value.

Instead of this procedure, the function call could return random data each time, or compose the data fresh each time, or whatever is required, but the beauty comes that, wherever we need to handle cable types, we make a call to ```(CableTypeInformation)```, which ensures a consistent kind of access to the data.

This methodology has been used to almost universally replace global variable data with calls to functions.

