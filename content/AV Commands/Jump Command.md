---
type: AutoCADCommand
commandName: Jump
blurb: Toggles the state of the *Jump* variable, which controls whether cables jump or not
aliases:
  - Jump
tags:
  - AutoCADCommand
  - unreviewed
cmdAliases: 
categories:
  - Cable
dwgtypes:
  - "[[AV-300 - Functional]]"
---
# Jump
Toggles the state of the *Jump* variable, which controls whether cables jump or not



## Use
		Controls whether the intersection jumps will be applied to the selected cables during the [[LOOP command|LOOP]] command.
		The [[Jump command|Jump]] command will report the current status of *Jump* to the command line:



## Procedure
		<span class=cmdPrompt>Jump is now OFF</span> or <span class=cmdPrompt>Jump is now ON</span>
		You can also see the current state of *Jump* in the first prompt line of the [[Loop command|Loop]] command.
