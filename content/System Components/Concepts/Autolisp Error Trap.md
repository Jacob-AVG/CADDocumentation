---
type: LISPSystemConcept
tags:
---
## Autolisp Error Trap
There is always an error trap function existent in the AutoLISP namespace.  It is called \*error\*.  This symbol should normally not be assigned to, or scoped.

In a basic one-off autolisp function, we can do the following:
```LISP
(defun error-test ())
	(setq TempErr *error*)
	(setq *error* trap)
	
	(setq int (getint "\nEnter Number: "))
	(setq Result (apply (function sqrt) (list int)))
	
	(alert (strcat "Result = " (rtos Result)))
	(princ)
	)


(defun trap (errmsg)
	(setq *error* temperr)
	(alert errmsg)
	(alert "There was an error!")
	(princ)
)
```

In the example above, we are setting \*error\* to the function **trap**.  This means that if there is any lisp problem, **trap** will be called.

In the example above, **trap** doesn't really do much. It can be made much more sophisticated.  It also should be reset at the end of a normal running of error-test, which is missing from the example.  Scoping of variables is also missing.

In the AlignedVisionGroup AutoLISP system, the error trap, and other related concerns, are managed by [[InitErr]] and [[Reset]]
