---
type: AutoCADCommand
commandName: ChangeLabels
blurb: Change the Value of a Label and its Twin
aliases:
  - ChangeLabels
tags:
  - AutoCADCommand
cmdAliases: 
categories: 
dwgtypes:
  - "[[AV-300 - Functional]]"
---
# ChangeLabels
`= this.blurb `

---
## Use
After [[Cable Label|cable labels]] are placed, it can be tricky to change existing labels' values.
The built-in AutoCAD command **Find** may be used, 
but **ChangeLabels** is purpose built, and should be faster.

Also, labels at both ends of a cable will be replaced at once.

---
## Procedure
![[CLsDialog.png|FloatRight]]To change label values:
- Select an existing label
- Provide a new value in the dialog, and click <span class=cmdDialogButton>OK</span>
The selected label and its sibling (if there is one) will be relabelled.

You may not provide a value which is already in use in another label pair elsewhere on the drawing.
If you do, you will be alerted to this fact, and will need to provide a new, unique label.
