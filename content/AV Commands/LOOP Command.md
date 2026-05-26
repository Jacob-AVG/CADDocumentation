---
type: AutoCADCommand
commandName: LOOP
blurb: Add loops to cables where they intersect
aliases:
  - LOOP
tags:
  - AutoCADCommand
cmdAliases: 
categories:
  - Cable
dwgtypes:
  - "[[AV-300 - Functional]]"
---
# LOOP
Add loops to cables where they intersect

---
## Use
![[CablesUnlooped.png|FloatRight]]Cables are drawn as polylines without any fillets on the corners, as they are easier to work with, stretch, etc, if they are composed of only straight lines.

![[CablesLooped.png|FloatRight]]However, when it comes time to print the functional drawing, it looks nicer if the cables have filleted corners, and also that the cables appear to jump over each other where they cross.

This can be accomplished by running the command [[LOOP Command|LOOP]]














---
## Procedure
<span class=cmdPrompt>Select the lines to loop (Jump is ON):</span>
<span class=cmdPrompt>Select objects:</span> Select the cables that you want to have looped.
Because of the fact that the [[LOOP Command|Loop]] command will need to analyze all selected lines, and figure out if they intersect, where, and at what angle, 
the number of cables selected will increase the amount of work necessary in a exponential rate.  For this reason, it's best to run the [[LOOP Command|Loop]] command with a limited number of cables.
Limiting yourself to a single funcFrame at a time is a good rule of thumb.


The related command [[Jump Command|Jump]] will toggle the *Jump* setting.
This controls whether the intersection jumps will be applied to the selected cables.
You can see the current state of *Jump* in the first prompt line of the [[LOOP Command|Loop]] command.


[[LOOP Command|Loop]] is the opposite of the command [[DeLoop Command|DeLoop]]
