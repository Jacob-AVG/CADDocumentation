---
type: CADSystemConcept
---

AutoLISP allows the definition of custom commands, which is done in the following way:

```LISP
(defun C:CoolNewCommand ()
	(alert "I am a new command")
)
```

This defines a command that can be launched in AutoCAD by typing "CoolNewCommand" into the command prompt.

Anything within the body will try to run.


![[InitErr#Commands require Error Traps]]

Knowing that, most commands started looking like the following:
```LISP
(defun C:CoolNewCommand ()
	(initerr)
	;;;Possible calls to AV:Vars to set system variable values
	(alert "I am a new command!")
	(reset)
	)
```


After a number of years, I started to do some more complex things with command definitions, and that led to several [[LISP Command Types]]
