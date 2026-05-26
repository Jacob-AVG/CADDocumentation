---
type: AutoCADCommand
commandName: BubbleFix
blurb: Fix moved bubbles, and mark ones that have more or less than 2
aliases:
  - BubbleFix
tags:
  - AutoCADCommand
  - unreviewed
cmdAliases:
  - FixBubbles
categories:
  - Bubbles
dwgtypes:
  - "[[AV-300 - Functional]]"
---
# BubbleFix
Fix moved bubbles, and mark ones that have more or less than 2



If [[Bubbler Command|bubbles]] are moved from one functional frame to another,
The drawing number reference in the lower half of the bubbles will no longer be correct.
This can be a pain in the ass to fix manually, because remembering things, and editing attributes is "hard".
Run [[BubbleFix Command|BubbleFix]], and all bubbles in the drawing will be analyzed, and broken into 3 groups:
	<dl>
	
		<dt>Properly linked Bubble Pairs</dt>
		<dd>Bubbles which have exactly 1 sibling.</dd>
		<dd>Bubble pairs will have their drawing references checked, and corrected if necessary.</dd>
		<dd>If one of these bubbles if found outside of a frame, it will be marked with a revcloud.</dd>

		<dt>"Lonely" Bubbles</dt>
		<dd>Bubbles which don't have a sibling.</dd>
		<dd>They will be marked with a revcloud.</dd>

		<dt>"Crowded" Bubbles</dt>
		<dd>Bubbles which have more than 1 sibling, because 3's a crowd.</dd>
		<dd>They will be linked with a [[LinkBubbles command|Link]] polyline.
		You will need to delete one of these.</dd>

	</dl>
