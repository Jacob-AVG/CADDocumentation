---
type: AutoCADCommand
commandName: AutoTexter
blurb: Auto-Incrementing text relabeller
aliases:
  - AutoTexter
tags:
  - AutoCADCommand
cmdAliases:
  - AT
categories:
  - Text
  - Sequential
dwgtypes:
  - "[[Any Drawing]]"
  - "[[AV-000 - General]]"
---
# AutoTexter
Auto-Incrementing text relabeller
## Procedure
- [[#The AutoTexter Dialog|Define settings in the dialog]]
- [[#Select text entities to apply labels to]]

---
## The AutoTexter Dialog
![[AutoTexter-Dialog.png|FloatRight]]<dl>
		<dt><span class=cmdDialog>Prefix:</span></dt>
		<dd>Supply a constant prefix.
		This prefix will be used at the beginning of all affected text entities.</dd>

		<dt><span class=cmdDialog>Suffix:</span></dt>
		<dd>Supply a constant suffix.
		This suffix will be used at the end of all affected text entities.</dd>
		
		<dt><span class=cmdDialog>Add Spaces</span></dt>
		<dd>Check this box to add spaces between the prefix, number, and suffix.</dd>

		<dt><span class=cmdDialog>Preview</span></dt>
		<dd>A preview of the first composed string will be displayed here, for preview purposes.</dd>

		<dt><span class=cmdDialog>Increment:</span></dt>
		<dd>Supply an amount by which the numerical component will be incremented at each step.
		The default value is 1, but you may provide any integer, even negative numbers.</dd>

		<dt><span class=cmdDialogButton>OK</span></dt>
		<dd>Upon accepting the current settings, you will proceed to the labelling stage.</dd>

	</dl>


## Select text entities to apply labels to

Select text entities in the order that you want, in order to incrementally label them according to the settings from the dialog.

### Elements that you may select during AutoTexter:
- Text in the current space
- [[AcDbMText|MText]] in the current space
- [[AcDbAttribute|Attributes]] of blocks in the current space
- Panel label text created using [[PCLabel Command|PCLabel]]

---
## Related Commands
```dataview
TABLE WITHOUT ID
	link(file.link, commandName) AS " ", blurb as ""
FROM "AutoCAD Command Reference"
WHERE contains(categories, this.categories[0]) AND commandName != this.commandName
```
