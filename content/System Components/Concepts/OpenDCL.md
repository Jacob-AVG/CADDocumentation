---
tags:
  - AutoCAD/LISP/Standards
type: CADSystemConcept
---

# What is it?
OpenDCL is a runtime that allows for complex dialogs. It is an extension of [[Basic DCL|DCL.]] It comes in two parts, the [[#Studio|studio]], used for designing the dialogs, and the [[#Runtime|runtime]], which the AutoCAD user will use.

## Studio
The OpenDCL studio must be installed by the AutoCAD admin who wants to make changes to the dialog definitions that are used by the CAD System. It is a windows application that allows for the visual design of dialogs and panels. It's pretty sweet

## Runtime
The OpenDCL runtime is required by any user who will be using commands that call OpenDCL dialogs. It is part of the [[Setup the AutoCAD System#OpenDCL|system installation process.]]


# What can it do?
OpenDCL has a number of advantages over [[Basic DCL|basic DCL]] that make it well worth the price of admission:
- [[What you see is what you get|WYSIWYG]] design
- Better function naming compared to the base DCL functions
- Many different types of controls
	- Complex listboxes
	- Drawing/Block preview
- Runtime changes to dialog elements, allows for changing dialogs
	- Colour
	- Size
	- Hidden
