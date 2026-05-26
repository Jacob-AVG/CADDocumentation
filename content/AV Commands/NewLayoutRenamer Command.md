---
type: AutoCADCommand
commandName: NewLayoutRenamer
blurb: Rename newly created layouts
aliases: [NewLayoutRenamer]
tags: [AutoCADCommand,unreviewed]
cmdAliases:
categories: [Layout]
dwgtypes: 
  - "[[Any Drawing]]"
---
# NewLayoutRenamer
Rename newly created layouts



When you copy a layout, "AV-301a", for example,
the new layout will be created with the name "AV-301a (2)".
It is incredibly useful to be able to copy layouts,
and being able to rename them quickly would be helpful,
but layout names aren't accessible with the built-in find-&-replace tool in <a href="http://usa.autodesk.com/adsk/servlet/index?siteID=123112&id=1109794">
AutoCAD</a>.


[[NewLayoutRenamer Command|NewLayoutRenamer]] allows for quick renaming of new layouts created by copying.

## Procedure

	- 
		<dl>
			<dt><span class=cmdDialog>Provide the old number</span></dt>
			![[NewLayoutRenamer-OldName.png|FloatRight]]
			<dd>Supply the contents in the newly created layout(s)'s name that you want to replace.
			Ignore the trailing " (2)", as the renaming tool will take care of it.</dd>
			<dd>In the example above, you could supply "1", if you were planning on renaming to "AV-302a",
			or "a" if you were planning on renaming to "AV-301b".</dd>
		</dl>
	

	
	- 
		<dl>
			<dt><span class=cmdDialog>Provide the new number</span></dt>
			![[NewLayoutRenamer-NewName.png|FloatRight]]
			<dd>Supply the contents that you would like to use instead of the previous provided value in the newly created layout names.</dd>
			<dd>In the example above, you would now supply "2", if you were planning on renaming to "AV-302a",
			or "b" if you were planning on renaming to "AV-301b".</dd>
		</dl>
	

	- Upon accepting the new number, all applicable layouts will be renamed according to the values provided.


This command is most useful in batch situations:

	- Lay out [[PutFrames command|functional frames]] in a grid,
			with drawing numbers incrementing by row, and letter by frame, which is the default mode.
	- Set up the first viewport on the first layout to be looking at the frame in the bottom-left, "AV-301a".
	- Copy the layout "AV-301a" to the end.
	- Use [[NewLayoutRenamer command|NewLayoutRenamer]] to rename "a" to "b"
	- Use [[PanRightSmall command|PanRightSmall]] in the viewport in the new layout to move to the next frame over.
	- Repeat steps 3-5, moving up the alphabet, to create all "AV-301x" drawings.
	- Select all AV-301a drawings, and copy to the end.
	- Use [[NewLayoutRenamer command|NewLayoutRenamer]] to rename "301" to "302".
	- Go through all the "AV-302" drawings, and use [[PanUpSmall command|PanUpSmall]] to move them up to the next row.
	- Repeat steps 7-9 to create all drawings.
	- Use [[DNameFix command|DNameFix]] and [[GetInfoForLayout command|GetInfoForLayout]] on each layout to sync information with the frames.

