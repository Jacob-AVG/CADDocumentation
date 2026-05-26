---
type: AutoCADCommand
commandName: UpdateAssetTags
blurb: Add or update asset tags on each piece of functional equipment.
aliases:
  - UpdateAssetTags
tags:
  - AutoCADCommand
cmdAliases: 
categories: 
dwgtypes:
  - "[[AV-300 - Functional]]"
---
# UpdateAssetTags
`= this.blurb `

## Use
Each piece of [[Equipment Block|Equipment]] in a functional drawing will be scanned for information during [[GearLister Command|GearLister]] operations. Part of that information is meant to be a unique identifier. Originally this was the CAD handle of the entity. This was guaranteed to be unique in the drawing, and worked just great.

But when we run GearLister, it outputs that handle, and the programmers cannot identify what things on the drawing from handles, they don't have access to that.

UpdateAssetTags puts a unique identifier next to each piece of equipment which is plottable, so that other items on the drawings can be related to items on a gearlist.

## Procedure
Run the UpdateAssetTags command, and all of the equipment in the current drawing will have its AssetTag attribute updated to reflect the CAD handle of the entity.