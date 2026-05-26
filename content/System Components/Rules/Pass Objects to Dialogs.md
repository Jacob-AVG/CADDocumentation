---
tags:
  - AutoCAD/LISP/Rules
type: CADSystemConcept
---
# What?
When working with a dialog, it's best to wrap up all of the options from that dialog into a single [[AssocObj|object]]. 

# Why?
Benefits of doing this:
- On successful dialog exit, a single object is returned. This simplifies handling the output of the dialog.
- On launching a dialog, a single object can be passed in to represent 
	- Selected Object Settings
	- Default New Settings
