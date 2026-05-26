---
type: AutoCADCommand
commandName: RemoveAllObjectReactors
blurb: Remove all object reactors from all objects
aliases: [RemoveAllObjectReactors]
tags: [AutoCADCommand,unreviewed]
cmdAliases:
categories: [Admin, Functional, Reactors, Cleanup]
dwgtypes: 
 - "[[Any Drawing]]"
---
# RemoveAllObjectReactors
Remove all object reactors from all objects



"Reactors" are an AutoCAD concept whereby the AutoCAD application can cause objects to react to various events in the application itself.
The reactors were being used at one point to link cables with their siblings, with their labels, with their bubbles, etc.
These connections can start to step on each other, making it very difficult to troubleshoot problems.

One of the ways of dealing with this problem was to remove all object reactors from every object in the drawing.
[[RemoveAllObjectReactors Command|RemoveAllObjectReactors]] performs that specific task, leaving all objects without any reactors.
