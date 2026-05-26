---
type: AutoCADCommand
commandName: RevCombiner
blurb: Combine 2 revision objects into 1
aliases: [RevCombiner]
tags: [AutoCADCommand,unreviewed]
cmdAliases:
categories: [Revisions]
dwgtypes: 
 - "[[Any Drawing]]"
---
# RevCombiner
Combine 2 revision objects into 1



![[RevCombiner-Before.png|FloatLeft]]
![[RevCombiner-After.png|FloatRight]]

Combines two overlapping revision clouds into a single revision cloud.
Designed to work with [[WRev Command|WRev clouds]],
and works with [[RevScale Command|RevScale]].


>[!WARNING]
>Setting the revision scale using [[RevScale Command|RevScale]] is very important, ESPECIALLY IN PLAN DRAWINGS, because if the scale is 1, and you are in a metric plan, where the bubble is thousands of units large, the function that divides the generated box shits the bed.  Your drawing WILL crash!

