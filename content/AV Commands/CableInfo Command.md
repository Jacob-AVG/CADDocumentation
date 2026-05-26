---
type: AutoCADCommand
commandName: CableInfo
blurb: Get info about a smartcable
aliases:
  - CableInfo
tags:
  - AutoCADCommand
  - unreviewed
cmdAliases: 
categories:
  - Cable
  - Admin
dwgtypes:
  - "[[AV-300 - Functional]]"
---
# CableInfo
Get info about a smartcable



<span class=cmdPrompt>Select a cable to see it's info:</span> Select a cable to see its information.  This will display a dialog.
![[CableInfo.png|FloatRight]]
"Cable Type:" - Either SIMPLE if it is contained within a single drawing or BUBBLE if it traverses a bubble.
"Bubble:" - If this cable traverses a bubble, this will be the letter tag in the bubble.
"Label:" - If this cable has been labelled, and that label hasn't been deleted, this will be the contents of the label.

This command was supposed to return way more information, such as time and date of creation, who created it, and some other reactor information which has since become obsolete.
