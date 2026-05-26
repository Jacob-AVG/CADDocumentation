---
type: AutoCADCommand
commandName: TermStrip
blurb: Create a terminal strip block
aliases:
  - TermStrip
tags:
  - AutoCADCommand
  - unreviewed
cmdAliases:
  - TStrip
categories: 
dwgtypes:
  - "[[AV-300 - Functional]]"
---
# TermStrip
Create a terminal strip block




![[TermStrip.png|FloatRight]]
<span class=cmdPrompt>Specify the starting point or [Edit]:</span> Specify the input side of the first terminal in the strip.
<span class=cmdPrompt>How many terminals?</span> Provide an integer, representing the total number of terminals you would like on this strip.
The terminal strip block will be created where placed by the user.  The block will be named "AVG_TERMSTRIP_#" where # is the number of terminals.
<span class=cmdPrompt>Edit</span> Select an existing terminal strip block, and specify a new number of terminals.  A new termstrip block will be created, and the selected termstrip block will be replaced.
The terminal strip block is created with an attribute above the top of the block, allowing the user to apply a label.

## Terminal strip trivia

- The head of each screw is turned a random amount during block creation.
