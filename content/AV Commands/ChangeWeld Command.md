---
type: AutoCADCommand
commandName: ChangeWeld
blurb: Change an existing weld symbol
aliases:
  - ChangeWeld
tags:
  - AutoCADCommand
cmdAliases:
  - CWeld
categories:
  - Fabrication
dwgtypes:
  - "[[AV-500 - Panel]]"
  - "[[AV-600 - Detail]]"
---
# ChangeWeld
Change an existing weld symbol


---
## Use
The [[Weld Command|Weld]] command creates weld symbols as blocks with editable attributes.
Any of the text properties may be simply edited as any attribute would be. 
If you want to change a non-text property of a weld symbol,
[[ChangeWeld Command|ChangeWeld]] allows you to do so, altering the weld symbol block in place.


---
## Procedure

- [[#Select a weld symbol]]
- [[#Change its settings in dialog]]

---
### Select a weld symbol
![[Weld-Results.png|FloatRight]]
Select a weld symbol block created with [[Weld Command|Weld]].

---
### Change its settings in dialog
![[Weld-Dialog.png|FloatRight]]Upon selection of a valid weld symbol block, its properties will be analyzed, and the dialog from [[Weld Command|Weld]] will be displayed.
The settings can be changed in the dialog, and when <span class=cmdDialogButton>OK</span> is pressed, the weld symbol block will be updated in place, instead of drawing the leader.