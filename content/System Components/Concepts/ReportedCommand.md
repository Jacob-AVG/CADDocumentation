---
type: CADSystemConcept
---

A command whose use is recorded in the command history file for the user. 

A reported command is defined like this:
```LISP
(CMD:ReportedCommand "ODCLPrep" ODCLPrepCommand)
```

This will register the command "ODCLPrep", which will do the following:
- Call ReportCommandUse with the command name
- Call ODCLPrepCommand
- Possibly Affirm the user
- Call Reset to reset the error trap and exit silently