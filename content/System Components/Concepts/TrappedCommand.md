---
type: CADSystemConcept
---

A command that will be called from within the [[Error Trap]].

A trapped command is defined like this:
```LISP
(CMD:TrappedCommand "MakeODCLOutline" MakeODCLOutlineCommand)
```

This will register the command "MakeODCLOutline", which will do the following:
- Call [[InitErr]] to set up the error trap and set up variables
- Call MakeODCLOutlineCommand
- Possibly [[Affirm the User]]
- Call [[Reset]] to reset the error trap and exit silently

