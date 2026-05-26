---
type: AutoCADCommand
commandName: WRev
blurb: Aligned Vision Group Revision - Set or create a new rev layer, use it to create rev clouds about things.
aliases: [WRev]
tags: [AutoCADCommand,unreviewed]
cmdAliases:
categories: [Revisions]
dwgtypes: 
 - "[[Any Drawing]]"
---
# WRev
Aligned Vision Group Revision - Set or create a new rev layer, use it to create rev clouds about things.



{{note(text:[[SetDrawingScaleType Command|SetDrawingScaleType]] will be automatically run if needed at the start of the command.)}}
![[WRev-Results.png|FloatRight]]
Creates a revision cloud on a numbered revision layer,
and places a revision note block in the top-right corner of the revision cloud.
Revisions can be [[RevCombiner Command|combined]].

![[SetRevLayer-Dialog.png|FloatRight]]
Upon first running, the revision layer will be set, but can be changed using the command [[SetRevLayer Command|SetRevLayer]].
